# Fraud Detection Pipeline - ISO 20022 + Core Banking + XGBoost

README ini menjelaskan pipeline fraud detection yang fokus pada model supervised
XGBoost. Pipeline ini tidak memakai model unsupervised/anomaly detection. Input
eksternal tetap mengikuti struktur ISO 20022, lalu dipetakan dan diperkaya agar
linear dengan dataset training yang digunakan oleh model saat ini.

## Tujuan

- Menerima transaksi dengan format ISO 20022 atau ISO-like payload.
- Mengambil data saldo dan status rekening dari core banking.
- Mengambil data perilaku historis dari transaction history atau feature store.
- Mengubah semua data menjadi schema internal yang sama dengan dataset training.
- Menjalankan feature engineering yang konsisten dengan training.
- Menghasilkan risk score dari model XGBoost.
- Menghasilkan keputusan transaksi: `approve`, `review`, atau `block`.

## Scope Pipeline

Pipeline ini menggunakan:

- ISO 20022 sebagai sumber instruksi transaksi.
- Core banking sebagai sumber saldo dan status rekening.
- Transaction history sebagai sumber perilaku historis akun.
- XGBoost sebagai model utama untuk prediksi fraud.
- Rule-based decisioning sederhana untuk keputusan akhir.

Pipeline ini tidak menggunakan:

- Unsupervised model.
- Anomaly score.
- Graph risk score.
- Neo4j fraud ring detection.

Komponen tersebut bisa ditambahkan nanti, tetapi tidak wajib untuk MVP.

## High-Level Flow

```mermaid
flowchart LR
    A["Payment Channel / Bank Client"] --> B["ISO 20022 Message<br/>pacs.008 / pain.001"]

    B --> C["Scoring API<br/>POST /score"]
    C --> D["ISO 20022 Validator<br/>schema, required fields, amount, currency"]
    D --> E{"Valid ISO Message?"}

    E -- "No" --> E1["Reject Request<br/>400 Bad Request + validation errors"]
    E -- "Yes" --> F["ISO Parser<br/>extract transaction fields"]

    F --> G["PII Masking / Tokenization<br/>hash debtor account<br/>hash creditor account"]
    G --> H["Internal Transaction Draft<br/>step, transactionType, amount,<br/>initiator, recipient"]

    H --> I["Core Banking Query<br/>balance, account status,<br/>limit, currency"]
    H --> J["Transaction History Query<br/>txn count, unique counterparty,<br/>pair count, velocity"]

    I --> K["Enrichment Layer"]
    J --> K

    K --> L["Model-Aligned Schema<br/>same meaning as training dataset"]
    L --> M["Feature Engineering<br/>log amount, balance deltas,<br/>behavioral counts"]
    M --> N["XGBoost Pipeline<br/>preprocess + model"]
    N --> O["Risk Score<br/>fraud probability"]
    O --> P["Decisioning Rules<br/>approve / review / block"]
    P --> Q["API Response<br/>transaction_id, risk_score,<br/>decision, reasons, latency_ms"]
    Q --> R["Score Log<br/>features, score, decision, timestamp"]
```

## Data Sources

Fraud scoring membutuhkan tiga sumber data. Masing-masing sumber punya peran
berbeda.

| Sumber Data         | Peran                           | Data yang Diberikan                                                                    | Dipakai Untuk                           |
| ------------------- | ------------------------------- | -------------------------------------------------------------------------------------- | --------------------------------------- |
| ISO 20022           | Instruksi transaksi utama       | ID transaksi, waktu, nominal, mata uang, akun pengirim, akun penerima, tipe pembayaran | Membentuk transaksi yang akan dinilai   |
| Core Banking        | Kondisi rekening saat transaksi | Saldo, status rekening, limit, hold amount, currency rekening                          | Mengisi fitur saldo dan rule validasi   |
| Transaction History | Perilaku historis akun          | Jumlah transaksi, counterparty unik, histori pasangan transaksi, velocity              | Menghitung fitur behavioral untuk model |

## 1. ISO 20022 Input

ISO 20022 adalah sumber utama transaksi yang masuk ke API. Payload dapat berupa
XML ISO 20022 asli atau JSON ISO-like yang merepresentasikan field penting dari
ISO 20022.

Contoh payload JSON ISO-like:

```json
{
  "GrpHdr": {
    "MsgId": "MSG-20260601-0001",
    "CreDtTm": "2026-06-01T10:30:00Z",
    "NbOfTxs": "1"
  },
  "CdtTrfTxInf": {
    "PmtId": {
      "InstrId": "INS-0001",
      "EndToEndId": "E2E-20260601-0001",
      "TxId": "TX-20260601-0001"
    },
    "PmtTpInf": {
      "LclInstrm": {
        "Cd": "TRF"
      }
    },
    "IntrBkSttlmAmt": {
      "Ccy": "IDR",
      "value": 579160.0
    },
    "DbtrAcct": {
      "Id": {
        "Othr": {
          "Id": "4018807983755588"
        }
      }
    },
    "CdtrAcct": {
      "Id": {
        "Othr": {
          "Id": "30-0000345"
        }
      }
    }
  }
}
```

Field ISO yang dibutuhkan:

| Field ISO 20022                     | Contoh                 | Dipetakan ke Field Internal                  |
| ----------------------------------- | ---------------------- | -------------------------------------------- |
| `GrpHdr.MsgId`                      | `MSG-20260601-0001`    | `message_id`                                 |
| `GrpHdr.CreDtTm`                    | `2026-06-01T10:30:00Z` | `timestamp`, lalu dapat dikonversi ke `step` |
| `CdtTrfTxInf.PmtId.TxId`            | `TX-20260601-0001`     | `transaction_id`                             |
| `CdtTrfTxInf.IntrBkSttlmAmt.value`  | `579160.0`             | `amount`                                     |
| `CdtTrfTxInf.IntrBkSttlmAmt.Ccy`    | `IDR`                  | `currency`                                   |
| `CdtTrfTxInf.PmtTpInf.LclInstrm.Cd` | `TRF`                  | `transactionType`                            |
| `CdtTrfTxInf.DbtrAcct.Id.Othr.Id`   | `4018807983755588`     | `initiator` setelah hashing                  |
| `CdtTrfTxInf.CdtrAcct.Id.Othr.Id`   | `30-0000345`           | `recipient` setelah hashing                  |

Data yang tidak tersedia langsung dari ISO:

- Saldo pengirim sebelum transaksi.
- Saldo penerima sebelum transaksi.
- Status rekening.
- Limit transaksi.
- Riwayat transaksi pengirim.
- Riwayat transaksi penerima.
- Riwayat pasangan pengirim-penerima.

Data tersebut harus diambil dari core banking dan transaction history.

## 2. Core Banking Data

Core banking digunakan untuk mengambil kondisi rekening sebelum transaksi
diproses. Data ini penting karena model saat ini dilatih dengan field saldo.

Contoh response core banking:

```json
{
  "debtor_account": "4018807983755588",
  "creditor_account": "30-0000345",
  "debtor": {
    "account_status": "ACTIVE",
    "currency": "IDR",
    "ledger_balance": 1200000.0,
    "available_balance": 1180000.0,
    "hold_amount": 20000.0,
    "daily_limit": 5000000.0,
    "daily_used_amount": 750000.0
  },
  "creditor": {
    "account_status": "ACTIVE",
    "currency": "IDR",
    "ledger_balance": 350000.0,
    "available_balance": 350000.0,
    "hold_amount": 0.0
  }
}
```

Data core banking yang dibutuhkan:

| Data Core Banking           | Dipakai Untuk                      | Field Internal / Rule                |
| --------------------------- | ---------------------------------- | ------------------------------------ |
| Debtor available balance    | Saldo pengirim sebelum transaksi   | `oldBalInitiator`                    |
| Creditor available balance  | Saldo penerima sebelum transaksi   | `oldBalRecipient`                    |
| Transaction amount dari ISO | Menghitung saldo setelah transaksi | `newBalInitiator`, `newBalRecipient` |
| Debtor account status       | Rule validasi                      | block jika tidak `ACTIVE`            |
| Creditor account status     | Rule validasi                      | block jika tidak `ACTIVE`            |
| Account currency            | Rule validasi                      | harus cocok dengan currency ISO      |
| Daily limit                 | Rule validasi                      | block/review jika melewati limit     |
| Daily used amount           | Rule validasi                      | cek sisa limit harian                |
| Hold amount                 | Validasi available balance         | memastikan saldo tersedia benar      |

Perhitungan saldo untuk model:

```text
oldBalInitiator = debtor.available_balance
newBalInitiator = oldBalInitiator - amount - fee

oldBalRecipient = creditor.available_balance
newBalRecipient = oldBalRecipient + amount
```

Jika fee tidak digunakan:

```text
newBalInitiator = oldBalInitiator - amount
```

## 3. Transaction History Data

Transaction history digunakan untuk menghitung fitur perilaku historis. Fitur ini
memang dibuat melalui feature engineering, tetapi bahan mentahnya harus berasal
dari riwayat transaksi sebelumnya.

Pada notebook training, fitur historis dihitung dari seluruh dataset. Untuk API
real-time, fitur yang sama harus dihitung dari database transaksi, feature store,
atau mock history dari dataset.

Contoh response transaction history:

```json
{
  "initiator": "hash_4018807983755588",
  "recipient": "hash_30-0000345",
  "initiator_txn_count_before": 127,
  "recipient_txn_count_before": 93,
  "initiator_unique_recipients_before": 17,
  "recipient_unique_initiators_before": 22,
  "pair_txn_count_before": 3,
  "initiator_txn_count_5m": 2,
  "initiator_txn_count_1h": 8,
  "initiator_total_amount_24h": 2500000.0
}
```

Data transaction history yang dibutuhkan untuk model saat ini:

| Data History                                | Dipakai Untuk Field Model     | Cara Hitung                                                     |
| ------------------------------------------- | ----------------------------- | --------------------------------------------------------------- |
| Total transaksi pengirim sebelumnya         | `initiator_txn_count`         | count transaksi dengan initiator yang sama + transaksi saat ini |
| Total transaksi penerima sebelumnya         | `recipient_txn_count`         | count transaksi dengan recipient yang sama + transaksi saat ini |
| Jumlah penerima unik dari pengirim          | `initiator_unique_recipients` | distinct recipient untuk initiator tersebut                     |
| Jumlah pengirim unik ke penerima            | `recipient_unique_initiators` | distinct initiator untuk recipient tersebut                     |
| Jumlah transaksi pasangan pengirim-penerima | `pair_txn_count`              | count transaksi dengan pair yang sama + transaksi saat ini      |

Fitur tambahan yang bisa digunakan nanti:

- `initiator_txn_count_5m`
- `initiator_txn_count_1h`
- `initiator_total_amount_24h`
- `recipient_total_amount_24h`
- `pair_total_amount_24h`

Catatan: fitur tambahan ini belum dipakai oleh model artifact saat ini kecuali
model dilatih ulang dengan fitur tersebut.

## Internal Model Schema

Setelah ISO diparsing, data core banking diambil, dan transaction history
dihitung, semua data digabung menjadi schema internal yang linear dengan dataset
training.

Schema dataset training saat ini:

```text
step
transactionType
amount
initiator
oldBalInitiator
newBalInitiator
recipient
oldBalRecipient
newBalRecipient
isFraud
```

Untuk inference, `isFraud` tidak dikirim karena itu label target.

Contoh internal transaction setelah enrichment:

```json
{
  "step": 744,
  "transactionType": "TRANSFER",
  "amount": 579160.0,
  "initiator": "hash_4018807983755588",
  "oldBalInitiator": 1180000.0,
  "newBalInitiator": 600840.0,
  "recipient": "hash_30-0000345",
  "oldBalRecipient": 350000.0,
  "newBalRecipient": 929160.0,
  "initiator_txn_count": 128,
  "recipient_txn_count": 94,
  "initiator_unique_recipients": 17,
  "recipient_unique_initiators": 22,
  "pair_txn_count": 4
}
```

## Feature Engineering

Feature engineering harus sama antara training dan inference. Saat ini model
memakai fitur berikut dari `feature_config.json`:

```text
amount
log_amount
oldBalInitiator
newBalInitiator
oldBalRecipient
newBalRecipient
delta_initiator
delta_recipient
initiator_txn_count
recipient_txn_count
initiator_unique_recipients
recipient_unique_initiators
pair_txn_count
transactionType
```

Fitur turunan yang dihitung:

```text
log_amount = log1p(amount)
delta_initiator = newBalInitiator - oldBalInitiator
delta_recipient = newBalRecipient - oldBalRecipient
```

Fitur historis:

```text
initiator_txn_count = initiator_txn_count_before + 1
recipient_txn_count = recipient_txn_count_before + 1
pair_txn_count = pair_txn_count_before + 1
```

Untuk unique counterparty:

```text
initiator_unique_recipients =
  previous unique recipients for initiator
  + 1 if recipient is new for this initiator

recipient_unique_initiators =
  previous unique initiators for recipient
  + 1 if initiator is new for this recipient
```

## XGBoost Prediction

Model artifact saat ini:

```text
fraud_xgb_model.joblib
```

Konfigurasi fitur:

```text
feature_config.json
```

Prediction flow:

```text
model_input_df
-> preprocessing pipeline
-> XGBoost predict_proba
-> risk_score
```

Contoh output model:

```json
{
  "transaction_id": "TX-20260601-0001",
  "risk_score": 0.83
}
```

## Decisioning Rules

Risk score dari XGBoost digabung dengan rule sederhana. Rule ini bukan pengganti
model, tetapi guardrail untuk kondisi rekening dan limit.

Contoh rule:

```text
if debtor_status != ACTIVE:
    decision = block

elif creditor_status != ACTIVE:
    decision = block

elif currency_from_iso != account_currency:
    decision = block

elif amount > debtor_available_balance:
    decision = block

elif amount + daily_used_amount > daily_limit:
    decision = review

elif risk_score >= 0.80:
    decision = block

elif risk_score >= 0.50:
    decision = review

else:
    decision = approve
```

Contoh API response:

```json
{
  "transaction_id": "TX-20260601-0001",
  "risk_score": 0.83,
  "decision": "block",
  "reasons": ["high_model_risk"],
  "latency_ms": 45
}
```

## End-to-End Data Mapping

| Field Akhir untuk Model       | Sumber              | Cara Mendapatkan                                                 |
| ----------------------------- | ------------------- | ---------------------------------------------------------------- |
| `step`                        | ISO 20022           | Konversi dari `GrpHdr.CreDtTm` ke time bucket                    |
| `transactionType`             | ISO 20022           | Mapping dari `PmtTpInf.LclInstrm.Cd`                             |
| `amount`                      | ISO 20022           | Ambil dari `IntrBkSttlmAmt.value`                                |
| `initiator`                   | ISO 20022           | Ambil debtor account, lalu hash                                  |
| `recipient`                   | ISO 20022           | Ambil creditor account, lalu hash                                |
| `oldBalInitiator`             | Core Banking        | Debtor available balance sebelum transaksi                       |
| `newBalInitiator`             | Core Banking + ISO  | `oldBalInitiator - amount - fee`                                 |
| `oldBalRecipient`             | Core Banking        | Creditor available balance sebelum transaksi                     |
| `newBalRecipient`             | Core Banking + ISO  | `oldBalRecipient + amount`                                       |
| `log_amount`                  | Feature Engineering | `log1p(amount)`                                                  |
| `delta_initiator`             | Feature Engineering | `newBalInitiator - oldBalInitiator`                              |
| `delta_recipient`             | Feature Engineering | `newBalRecipient - oldBalRecipient`                              |
| `initiator_txn_count`         | Transaction History | Count history initiator + current transaction                    |
| `recipient_txn_count`         | Transaction History | Count history recipient + current transaction                    |
| `initiator_unique_recipients` | Transaction History | Distinct recipients for initiator                                |
| `recipient_unique_initiators` | Transaction History | Distinct initiators for recipient                                |
| `pair_txn_count`              | Transaction History | Count history for initiator-recipient pair + current transaction |

## Recommended Project Structure

Struktur berikut direkomendasikan untuk mengubah notebook menjadi service:

```text
.
├── README.md
├── feature_config.json
├── fraud_xgb_model.joblib
├── iso20022_mapper.py
├── features.py
├── core_banking_mock.py
├── history_store.py
├── api.py
├── requirements.txt
├── modeling_fraud_detection.ipynb
├── eda_payment_transactions.ipynb
└── data/
    ├── core_accounts_mock.csv
    └── transaction_history_mock.csv
```

Peran file:

| File                     | Peran                                                   |
| ------------------------ | ------------------------------------------------------- |
| `iso20022_mapper.py`     | Parse ISO 20022 dan mapping ke schema internal          |
| `features.py`            | Feature engineering yang dipakai training dan inference |
| `core_banking_mock.py`   | Simulasi core banking untuk saldo dan status rekening   |
| `history_store.py`       | Simulasi transaction history atau feature store         |
| `api.py`                 | FastAPI endpoint `/score`                               |
| `feature_config.json`    | Daftar fitur yang dibutuhkan model                      |
| `fraud_xgb_model.joblib` | Artifact model XGBoost                                  |

## Implementation Priority

Urutan implementasi yang disarankan:

1. Buat `features.py` dari logic feature engineering notebook.
2. Buat `iso20022_mapper.py` untuk mapping ISO ke schema internal.
3. Buat mock core banking dari dataset atau file CSV.
4. Buat mock transaction history dari dataset.
5. Buat FastAPI endpoint `POST /score`.
6. Load `fraud_xgb_model.joblib` dan `feature_config.json`.
7. Tambahkan decisioning rules.
8. Log hasil score untuk monitoring dan feedback.

## Key Principle

API boleh menerima data dalam bentuk ISO 20022, tetapi model tidak boleh membaca
ISO langsung. Model harus menerima schema internal yang sama maknanya dengan
dataset training.

```text
ISO 20022
-> mapping
-> enrichment from core banking and transaction history
-> model-aligned schema
-> feature engineering
-> XGBoost prediction
-> decision
```

Prinsip ini menjaga agar prediksi tetap konsisten dengan data yang digunakan
saat training.
