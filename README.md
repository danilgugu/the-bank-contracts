# the-bank-contracts

Protobuf contracts between the services of The Bank, with the generated Go code.

> Part of [**The Bank**](https://github.com/danilgugu/the-bank), a portfolio project: a mock bank with no real money that tackles real fintech problems.

## Use

```bash
go get github.com/danilgugu/the-bank-contracts
```

The services speak [Connect](https://connectrpc.com), so the same endpoints also accept plain JSON over HTTP.

## Conventions

- IDs are UUIDs, sent as strings.
- `Money` is a whole number of minor units (cents for USD) with a currency code.

## Ledger

| Call | Behaviour |
|---|---|
| `Onboard` | Opens the User's USD Account and issues the welcome bonus. Repeating it changes nothing. |
| `GetAccount` | Returns the balance and the Overdraft Limit. |
| `Transfer` | Moves money once per `transfer_id`. Repeating the same request returns the same Entry. |
| `ListActivity` | Returns the newest Postings first. `limit` is 50 by default and 100 at most. For the next page, set `before_posting_id` to the last `posting_id` you received. `transfer_id` is empty for Issuances. |

### Errors

A refused request carries an `ErrorDetail` with a reason.

- **With a reason:** no money moved, except for `TRANSFER_ID_CONFLICT`.
- **`TRANSFER_ID_CONFLICT`:** this `transfer_id` was already used for a different transfer, and that one went through. It is a bug in the caller. Never mark the Transfer as failed because of it.
- **Without a reason:** the outcome is unknown. Retry with the same `transfer_id`.

A refusal does not use up the `transfer_id`, so sending it again later can succeed. Never resend a Transfer that is marked as failed.

## Change a contract

You need Go and [Buf](https://buf.build/docs/cli/installation/).

1. Edit the files in `proto/`.
2. Run `buf lint` and `buf generate`.
3. Commit `gen/` together with the change.

Versions are git tags such as `v0.1.0`. A published tag is never moved.
