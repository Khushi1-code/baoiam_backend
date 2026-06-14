# Payment Routes — Baoiam Backend

This module handles the complete Razorpay payment lifecycle for the baoiam ed-tech platform.
Built with FastAPI, SQLAlchemy, and Razorpay SDK.

---

## Owner
- **Intern 5:** Khushi
- **GitHub:** [Khushi1-code/baoiam_backend](https://github.com/Khushi1-code/baoiam_backend)
- **File:** `app/routes/payment_router.py`

---

## Summary
When a user buys a course, this module:
1. Creates a Razorpay payment order and saves it as `pending` in the database
2. Receives webhook from Razorpay after payment and verifies it using HMAC-SHA256
3. Updates payment status to `success` or `failed` in the database
4. Allows users to check their payment status anytime

---

## API Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/payment/create-order` | JWT | Creates Razorpay order for a course |
| POST | `/payment/webhook` | Razorpay Signature | Verifies and confirms payment |
| GET | `/payment/status/{order_id}` | JWT | Returns current payment status |

---

## Local Setup

**1. Clone & enter the repo**
```bash
git clone https://github.com/Khushi1-code/baoiam_backend.git
cd baoiam_backend
```

**2. Create & activate virtual environment**
```bash
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Mac/Linux
```

**3. Install dependencies**
```bash
pip install fastapi razorpay python-dotenv uvicorn sqlalchemy
```

**4. Setup environment variables**
```bash
cp .env.example .env
```
Fill in `.env` with your Razorpay test keys:
