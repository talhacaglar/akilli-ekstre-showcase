# Akıllı Ekstre

A bank statement analyzer that keeps the arithmetic in Python. The language model can select a reviewed explanation, but it cannot change a total.

[Watch the demo](https://talhacaglar.github.io/projects/akilli-ekstre/) · [MP4](media/ledger.mp4)

## The problem

A transfer between two accounts can look like new spending. Even a fluent explanation is misleading if it starts with the wrong total.

![CSV / XLSX → Reconcile → Calculate → Select text → Validate](media/flow.svg)

## My contribution

I separated statement parsing and reconciliation from the explanation service. Python computes the figures. The optional model chooses entries from an approved catalog. I check the response against a Pydantic schema before display or caching.

Restricting the model to catalog entries limits how freely it can explain a result. In return, a rejected response leaves the calculated values intact. Account names, IBANs and transaction descriptions stay outside the model request.

## What I checked

In the recorded example, the dashboard shows a savings estimate of ₺80–120. Requesting an explanation on the recommendations page keeps the same range. The interface runs against synthetic API responses.

105 explanation service tests passed with simulated providers and HTTP transports. The tests cover rejected output, caching and recovery from repeated failures. This count refers to the explanation module only.

<img src="media/ledger.png" alt="Chrome recording of the actual interface with synthetic test data. No customer statements or live model calls." width="780">

Chrome recording of the actual interface with synthetic test data. No customer statements or live model calls.

This repository documents a private project. Only the examples and design notes are included.
