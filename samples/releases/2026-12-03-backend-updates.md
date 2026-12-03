---
audience: US Boss/teams/investors
channel: Mattermost
goal: 通知發布後端 OTP API service 新版本
---

Hi @all,

I just released `otp-service` v0.7.0. There are no required actions for client apps.

- Configured Postgres to accept only local connections
- Made email addresses comparisons case-insensitive
- Added cleanup for expired OTPs, refresh tokens, and sessions.
- Increased the maximum length of `sessions.client_id` to 255 characters.
- The webhook now returns HTTP 204 for unknown users.
- The service now returns HTTP 400 when a client field exceeds its length limit.
- Fixed a bug where queries could return incomplete results without reporting an error.
- Removed dead code.

Please let me know if you have any questions. Thank you!

## 口說練習

提示關鍵字：v0.7.0 → client apps → incomplete results → cleanup

> I just released version 0.7.0 of the OTP service. If you work on a client app, you don’t need to change anything for this release. One fix worth calling out is that some queries could return only part of the results without reporting an error. I’ve fixed that and added cleanup for expired one-time passwords, refresh tokens, and sessions.

## 會議追問

*What happens if a client sends a field that’s too long?*

*The service returns an HTTP 400 Bad Request response. For the client ID on a session, the limit is now 255 characters.*
