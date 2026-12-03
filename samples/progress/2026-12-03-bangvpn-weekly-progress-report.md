---
audience: US Boss/teams/investors
channel: Mattermost
goal: 每週進度回報 - 回報本週 BangVPN 專案的工作進度
---

- Completed

  - Released otp-service v0.7.0. It fixes a bug that could cause queries to return incomplete results without reporting an error. The service also cleans up expired OTPs, refresh tokens, and sessions and now matches email addresses regardless of capitalization.

## 口說練習

提示關鍵字：v0.7.0 → incomplete results → expired data → email matching

> This week, I released version 0.7.0 of the OTP service. I fixed a bug where a query could return only some of the results and still appear to succeed. The service also cleans up expired one-time passwords, refresh tokens, and sessions. Another change is that it now treats uppercase and lowercase letters the same when matching email addresses.

## 會議追問

*How could the query bug affect an app using the service?*

*An app could get only part of the data it requested and treat it as the full result because the service didn’t report an error.*
