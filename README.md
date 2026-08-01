# Master Project Plan: SmartLink Automated WiFi Hotspot Business

**Project Name:** SmartLink WiFi Hotspot (Airtel ODU + MikroTik RouterBOARD + TP-Link EAP110-Outdoor)  
**Role:** Antigravity (Senior Project Manager)  
**Payment Gateway:** Paystack (`pk_live_7a6fe7da65394fb0b4cd5ac6ea686be93b1daffe`)  
**Status:** ✅ ALL PHASES COMPLETED & LIVE OPERATIONAL  

---

## 1. System Architecture Summary

```
[ Airtel ODU (WAN) ] ──► [ MikroTik Router (Gateway & RouterOS) ] ──► [ TP-Link EAP110 AP (Bridge Mode) ]
                                                                               │
                                                                   (Wireless Open SSID: "smart link")
                                                                               │
                                                                               ▼
                                                                [ SmartLink Landing Page (login.html) ]
                                                                               │
                                                                    (Select Package & Enter Phone/Email)
                                                                               │
                                                                               ▼
                                                                [ Paystack Payment Gateway Modal ]
                                                                               │
                                                                 (Bank Transfer / Card / USSD)
                                                                               │
                                                                               ▼
                                                     [ Hybrid Auto-Connect + Personal Pass Code Receipt ]
```

---

## 2. Product Pricing & Device Policy

| Package Name | Duration | Price (NGN) | Speed Limit (rx/tx) | Concurrent Devices | Re-login Policy |
|---|---|---|---|---|---|
| **Quick Pass** | 3 Hours | ₦200 | 5 Mbps Down / 2 Mbps Up | 1 Device | Allowed on new device once logged out of previous device |
| **Daily Unlimited** | 24 Hours (1 Day) | ₦500 | 5 Mbps Down / 2 Mbps Up | 1 Device | Allowed on new device once logged out of previous device |
| **Weekly Pass** | 7 Days (1 Week) | ₦2,500 | 7 Mbps Down / 3 Mbps Up | 1 Device | Allowed on new device once logged out of previous device |
| **Monthly Unlimited**| 30 Days (1 Month)| ₦8,000 | 10 Mbps Down / 5 Mbps Up | 1 Device | Allowed on new device once logged out of previous device |
| **VIP Friend Pass** | 1 Hour | FREE (Hidden)| 5 Mbps Down / 2 Mbps Up | 3 Devices | Login: `smart guests` / Password: `SmartIQ` |

---

## 3. Owner Notification & Audit Trail Workflow

1. **Paystack Real-Time Email Alerts:** Paystack automatically sends an instant transaction email to the business owner for every successful sale, containing Customer Phone Number, Email, Amount Paid, and Package details.
2. **Customer Pass Receipt:** On-screen modal displays the customer's personal voucher pass code with single-device enforcement (`shared-users=1`).
