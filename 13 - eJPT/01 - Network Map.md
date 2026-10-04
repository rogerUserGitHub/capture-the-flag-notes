# eJPT — Network Map

## Attacker Machine

|||
|---|---|
|IP||
|Interface||

---

## Host Tracker

| IP  | Hostname | OS  | Open Ports | Services | Credentials | Status |
| --- | -------- | --- | ---------- | -------- | ----------- | ------ |
|     |          |     |            |          |             |        |
|     |          |     |            |          |             |        |
|     |          |     |            |          |             |        |
|     |          |     |            |          |             |        |
|     |          |     |            |          |             |        |

**Status options:** `not started` / `enumerated` / `shell` / `root` / `done`

---

## Port Detail

Copy per host as needed.

### `<IP>`

```
nmap -p- -T4 <ip>
nmap -sC -sV -p <ports> <ip>
```

|Port|Service|Version|Notes|
|---|---|---|---|
|||||

---

## Pivot Routes

|From|To (internal range)|Method|Command|
|---|---|---|---|
|||SSH tunnel / chisel||

---

## Flags Found

|Flag|Value|Machine|
|---|---|---|
||||

---

## Network Diagram (text)

```
[Attacker]
    |
    | VPN
    |
[Gateway / .1]
    |
    |---- [Host A — 10.x.x.x]
    |---- [Host B — 10.x.x.x]
    |---- [Host C — 10.x.x.x — internal only, pivot via A]
```