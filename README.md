<div align="center">

# Dev Decision Journal

**Log engineering decisions with a confidence score, review them later, and measure how well-calibrated your judgment really is.**

[![Tests](https://github.com/abhinand-codes/dev-decision-journal/actions/workflows/tests.yml/badge.svg)](https://github.com/abhinand-codes/dev-decision-journal/actions/workflows/tests.yml)
![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?style=flat-square&logo=php&logoColor=white)
![Sanctum](https://img.shields.io/badge/Auth-Sanctum-2C5364?style=flat-square)

</div>

## The idea

Record a decision, the option you chose, and how confident you are (0–100). On the review date, mark whether it worked out. The API then compares your **stated confidence** with your **actual accuracy** and tells you whether you tend to be overconfident or underconfident.

## Features

- **Decision lifecycle:** `pending → awaiting_review → due → overdue → reviewed`. A scheduled command (`decisions:mark-awaiting-review`, daily at 00:05) moves decisions forward once their review date arrives.
- **Calibration scoring:** `CalibrationService` buckets reviews by confidence (0–9, 10–19, …) and reports accuracy and bias per bucket, plus overall accuracy, average confidence, and an overconfident/underconfident verdict. It needs at least 5 reviews to report.
- **Structured decisions:** context, options, assumptions, and tags. Assumptions are checked individually at review time.
- **Per-user data:** Sanctum token auth and a `DecisionPolicy` so users only ever see their own decisions.
- **Layered code:** Controller → Service → Repository (behind interfaces), with Form Requests and API Resources.

## API

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/register`, `/api/login` | Get an API token |
| `GET/POST/PUT/DELETE` | `/api/decisions` | CRUD for decisions |
| `POST` | `/api/decisions/{id}/review` | Record the outcome of a decision |
| `GET` | `/api/calibration` | Your calibration report |
| `GET` | `/api/tags` | Tags in use |

Example calibration response:

```json
{
  "total_reviews": 12,
  "overall_accuracy": 58.33,
  "average_confidence": 74.5,
  "overall_bias": -16.17,
  "calibration_buckets": [
    { "confidence_bucket": 70, "actual_accuracy": 50, "count": 6, "bias": -20 }
  ],
  "interpretation": "overconfident"
}
```

## Run locally

```bash
git clone https://github.com/abhinand-codes/dev-decision-journal.git
cd dev-decision-journal
composer install
cp .env.example .env && php artisan key:generate
php artisan migrate
php artisan serve
php artisan test            # decision API, calibration and scheduler tests (CI: PHP 8.2, 8.3, 8.4)
```

To run the scheduler locally: `php artisan schedule:work`.
