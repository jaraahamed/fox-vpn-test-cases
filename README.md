# Fox VPN manual test cases

This repository contains **820 manual test cases across 48 Excel workbooks** for the Fox VPN mobile app. The cases cover everyday tasks such as signing in and choosing a server, along with interruptions such as losing network access during a VPN session.

## Explore the test cases

Start with the [full workbook collection](Fox_VPN_test_cases/) or open a feature below. Each link leads to an Excel file on GitHub. Download the workbook to read the steps and expected results.

| Feature | Selected workbooks |
| --- | --- |
| Onboarding and authentication | [Splash screen](Fox_VPN_test_cases/1.splash_screen.xlsx) · [Login](Fox_VPN_test_cases/4.login_screen.xlsx) · [Password recovery](Fox_VPN_test_cases/7.forgot_password%28linke%20based%29.xlsx) |
| VPN connection | [Connect and disconnect](Fox_VPN_test_cases/8.home_screen_with_connect%26disconnect_button.xlsx) · [Connection status](Fox_VPN_test_cases/9.vpn_connection_status.xlsx) · [Protocols](Fox_VPN_test_cases/18.protocol.xlsx) |
| Server selection | [Server search](Fox_VPN_test_cases/13.search_server.xlsx) · [Favorites](Fox_VPN_test_cases/26.favorites_server_selection.xlsx) · [Streaming servers](Fox_VPN_test_cases/28.streaming_server.xlsx) |
| Traffic routing and protection | [Double VPN](Fox_VPN_test_cases/17.double_vpn.xlsx) · [Kill switch](Fox_VPN_test_cases/30.kill_switch.xlsx) · [Split tunneling](Fox_VPN_test_cases/31.split_tunneling.xlsx) |
| Accounts and subscriptions | [Devices](Fox_VPN_test_cases/15.device_list.xlsx) · [In-app purchases](Fox_VPN_test_cases/19.in_app_purchase.xlsx) · [Purchase history](Fox_VPN_test_cases/20.purchase_history.xlsx) |
| Performance and feedback | [Speed test](Fox_VPN_test_cases/48.speed_test.xlsx) · [Statistics](Fox_VPN_test_cases/49.statistic_page.xlsx) · [Server feedback](Fox_VPN_test_cases/47.server_feedback.xlsx) |

## Recorded results

The **Pass / Fail** column contains 15 passes and 2 failures, all in the [protocol workbook](Fox_VPN_test_cases/18.protocol.xlsx). Of the remaining cases, 527 are marked `N/A` and 276 have a blank result. These entries do not establish whether a test ran.

These counts describe the saved workbooks. They do not indicate the current app's pass rate.

## How to run a case

1. Download a copy of the relevant workbook and select a test case by ID.
2. Check the prerequisites and record the app version, device, operating system and network type.
3. Follow the steps and compare the observed behavior with the expected result.
4. Record the outcome in **Pass / Fail**. For a failure, add the actual behavior and a defect reference in **Comments**. Use test accounts and remove sensitive details from any evidence.

## Author

[Jara Ahamed](https://github.com/jaraahamed) · Software Quality Assurance Engineer
