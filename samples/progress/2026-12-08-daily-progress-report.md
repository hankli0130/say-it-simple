---
audience: US Boss/teams
channel: Mattermost
goal: 每日進度回報 - 回報昨日工作進度
---

- Yesterday, I finished the `Create PO` tutorial for Brushmo and sent it to the client.

- Using Masaomi-san’s specs, I added a feature that recommends how much to reorder. It uses lead time, target weeks of supply, and weekly inventory projections to calculate order quantities. It excludes promotional weeks when calculating average demand and takes minimum order quantities and case pack sizes into account.

- I also added support for promotions, temporary changes to target weeks of supply, and extra time for supplier delays. The team can now track completion and arrival dates for each PO.

## 口說練習

提示關鍵字：PO tutorial → reorder quantities → promotional weeks → PO dates

> Yesterday, I sent Brushmo the finished Create PO tutorial. I also added a feature that recommends how much to reorder. It looks at lead time, how many weeks of stock we want on hand, and our weekly inventory projections. When it calculates average demand, it leaves out promotional weeks. The team can also track completion and arrival dates for each PO.

## 會議追問

*How does the reorder feature handle minimum order quantities and case pack sizes?*

*It takes both into account when it recommends how much to order.*
