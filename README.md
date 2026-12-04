# ReconFlow

I’m building ReconFlow for e-commerce bookkeepers who need to explain how payment processor payouts line up with deposits in a bank account. The review starts with two exports and ends with a record of what matched and what still needs attention.

## How it works

1. Upload a CSV from the payment processor and a CSV from the bank. Preview the parsed rows before starting the reconciliation.
2. Review suggested matches alongside entries that need a closer look. For example, a payout without a corresponding deposit gives the bookkeeper a specific item to investigate.
3. Open the saved run and generate an HTML report to summarize the reconciliation. I’m currently testing how the pre-production system handles larger files and competing jobs.

[See ReconFlow in the portfolio](https://toluwase794.github.io/#reconflow)

## Why this repository contains an overview

I maintain the matching and processing implementation in a private repository as I develop ReconFlow. This public overview lets bookkeepers and interviewers see the workflow and its current stage.

Interviewers can request a walkthrough or a demonstration version that can be made public for review.

[Request an interview demo](mailto:tdeleosh@uoguelph.ca?subject=ReconFlow%20interview%20demo%20request)
