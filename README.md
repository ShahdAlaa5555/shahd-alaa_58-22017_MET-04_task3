# Task 3: Five questions, five charts

**Name:** Shahd Alaa
**ID:** 58-22017

The clubs had five questions about their ticket bookings, so I answered each one in `task3.ipynb` with pandas and Plotly: one chart and a short answer per question. I counted revenue as the sum of `total` over confirmed bookings only, and left cancelled bookings out everywhere. I picked each chart from the shape of the question, the way we did in Lab 9.

## What I found

- **Weekly revenue (line):** it rose every week to a peak of 4,610 EGP in the week of 26 October, then fell. I left out the incomplete first and last weeks.
- **Lead time (histogram):** students book a median of 11 days before the event; 32% book 7 days or less ahead.
- **Top club (bar):** Music, with 13,920 EGP, 49.2% of all revenue.
- **Early booking vs spending (scatter):** r = −0.05, so booking earlier doesn't mean spending more.
- **Ticket types (stacked bar):** VIP tickets are 71.8% of Music's revenue, 54.9% of Debate's and 50% of Robotics'; Football and Chess sold none.

## Run it

Python 3.12: `pip install -r requirements.txt`, then run the notebook top to bottom.
