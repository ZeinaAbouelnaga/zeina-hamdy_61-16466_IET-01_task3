# Task 3: Five questions, five charts

**Name:** Zeina Hamdy
**ID:** 61-16466

CSEN1095 Data Engineering, W26. `task3.ipynb` answers the five questions about the clubs' ticket bookings, each with one Plotly chart and one or two sentences.

## Files
- `task3.ipynb`: the analysis, saved with its outputs and running top to bottom.
- `bookings.csv`, `booking_tickets.csv`: the data, unchanged.
- `requirements.txt`: the packages (Python 3.12).
- `README.pdf`: the task description.

## Run it
```bash
python3.12 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```
Open `task3.ipynb`, select the `.venv` kernel and run all cells (the Setup cell also installs `requirements.txt`).

## Choices
- Revenue is the sum of `total` over confirmed bookings; cancelled bookings are left out of every question.
- `booked_at` is in UTC, so it is converted to Africa/Cairo time before taking booking dates and Monday-starting weeks.
- The first and last weeks of the data are incomplete and are left out of Q1 (stated on the chart).
