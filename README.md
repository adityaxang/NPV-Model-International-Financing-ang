# NPV Model — International Financing
GlobalMed Inc. — Cross-Border Capital Budgeting

## Project Overview
This project evaluates a cross-border pharmaceutical manufacturing investment by GlobalMed Inc. (European parent company) into an Indian subsidiary. The model computes project viability from both the subsidiary (India) and parent (Europe) perspectives — incorporating PPP-based exchange rate forecasting, DTAA tax treatment, Indian profit remittance regulations, and multi-metric evaluation using NPV, IRR, and MIRR.

## Files Included
•	NPV_model_InFin.xlsx — Complete model covering cash flows, PPP-derived exchange rates, tax computations, remittance scheduling, and NPV/IRR/MIRR outputs

## Workbook Sheet Structure
- Question — Full problem statement with all assumptions and answer requirements
- Exchange Rate — PPP-based EUR/INR forecast using India inflation declining from 7% to 3.25% and Europe constant at 3.5%
- Sales Share — Revenue build with 30 crore vials per year, price escalation via inflation plus ₹1.50 per alternate year
- Royalty — €0.015 per vial royalty converted to INR at each year's PPP-derived exchange rate
- Tax Liability — Indian and European tax workings with DTAA credit mechanism applied
- Subsidiary CF — Year-wise cash flows from the Indian subsidiary's perspective
- Parent CF — Remittance cash flows to GlobalMed after applying the 50/50 RBI remittance restriction
- NPV / IRR / MIRR — Final project evaluation discounted at 9.5% WACC and assessed against the 13% hurdle rate

## Project Assumptions
Investment & Asset Base
- Project Life:  6 Years
- Initial Investment:  ₹350 Crores in plant and machinery
- Scrap Value:  ₹20 Crores at end of Year 6
- Depreciation Method:  Straight-Line on net depreciable value of ₹330 Crores
- Annual Depreciation:  ₹55 Crores
- Initial Working Capital:  ₹80 Crores
- Additional WC (Yr 1–5):  ₹10 Crores at the start of each year
- WC Recovery:  Full recovery at end of Year 6

Production & Pricing
- Annual Production:  30 Crore Vials at 100% capacity utilisation
- Base Price (Year 1):  ₹22 per vial
- Price Escalation:  Annual inflation adjustment plus ₹1.50 per vial every alternate year
- India Inflation:  7% in Year 1, declining by 0.75 percentage points each year
- Europe Inflation:  3.5% constant throughout the project
- Production Cost:  42% of total revenues

Revenue Sharing & Taxation
- GlobalMed Revenue Share:  60% of total revenues
- Royalty:  €0.015 per vial
- India Corporate Tax:  25%
- Europe Corporate Tax:  32%
- DTAA Treatment:  Indian taxes paid are credited against European tax liability
- Tax Payment Timing:  Payable in the year following the year profits or remittances arise

Foreign Exchange & Remittance
- Spot Rate (Year 0):  €1 = ₹90
- Exchange Rate Method:  Purchasing Power Parity (PPP) — relative inflation parity formula
- Remittance Restriction:  Maximum 50% of profits remittable in the profit year; balance in next year

Cost of Capital
- WACC:  9.5% — used for NPV discounting
- Minimum Required Return:  13% — hurdle rate incorporating country and regulatory risk premium

## PPP-Derived Exchange Rate Forecast
- Year 0:  India Inflation: —      |  EUR/INR: ₹90.00
- Year 1:  India Inflation: 7.00%  |  EUR/INR: ₹93.04
- Year 2:  India Inflation: 6.25%  |  EUR/INR: ₹95.52
- Year 3:  India Inflation: 5.50%  |  EUR/INR: ₹97.36
- Year 4:  India Inflation: 4.75%  |  EUR/INR: ₹98.54
- Year 5:  India Inflation: 4.00%  |  EUR/INR: ₹99.01
- Year 6:  India Inflation: 3.25%  |  EUR/INR: ₹98.77

## Revenue Build
- Year 1:  Price ₹23.54/vial  |  Revenue ₹706.20 Cr  |  GlobalMed Share ₹423.72 Cr
- Year 2:  Price ₹23.38/vial  |  Revenue ₹701.25 Cr  |  GlobalMed Share ₹420.75 Cr
- Year 3:  Price ₹24.79/vial  |  Revenue ₹743.77 Cr  |  GlobalMed Share ₹446.26 Cr
- Year 4:  Price ₹24.62/vial  |  Revenue ₹738.49 Cr  |  GlobalMed Share ₹443.09 Cr
- Year 5:  Price ₹26.00/vial  |  Revenue ₹780.00 Cr  |  GlobalMed Share ₹468.00 Cr
- Year 6:  Price ₹25.81/vial  |  Revenue ₹774.38 Cr  |  GlobalMed Share ₹464.63 Cr

## Methodology
- Subsidiary Cash Flows — Compute EBIT to PAT to free cash flow including working capital movements and depreciation tax shield
- PPP Exchange Rates — Forecast EUR/INR annually using the relative inflation parity formula
- Royalty Conversion — Convert €0.015/vial royalty to INR at each year's PPP-derived exchange rate
- DTAA Application — Indian taxes paid are credited against European tax liability; residual European tax computed on remittances only
- Remittance Schedule — Apply 50/50 rule with one-year lag on the remaining balance
- Parent Cash Flows — Aggregate remittances net of European taxes, expressed as EUR cash flow
- NPV — Discount parent EUR cash flows at WACC of 9.5%
- IRR and MIRR — IRR computed on parent EUR cash flows; MIRR applies finance rate at WACC and a separate reinvestment rate
- Investment Decision — NPV greater than zero and IRR versus the 13% hurdle rate determine the Go/No-Go recommendation

## Skills Demonstrated
- Cross-border capital budgeting from both subsidiary and parent perspectives
- PPP-based foreign exchange rate forecasting using relative inflation parity
- DTAA tax credit structuring and computation
- Working capital scheduling and end-of-project recovery modelling
- NPV, IRR, and MIRR computation and interpretation
- Remittance restriction modelling under the Indian regulatory framework
- Multi-criteria investment decision framework incorporating risk-adjusted hurdle rates
