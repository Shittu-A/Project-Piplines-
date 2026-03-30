# 03-06 — DSCR and Debt Sizing Methodology
*Last updated: March 2026 | Part of: 03-financial series*
*Depends on: 01-01, 01-02*

---

## 1. Debt Sizing Approach

Project finance debt for Nigerian waste methane projects is sized based on the project's cashflows — specifically, the cashflows available for debt service (CFADS) must be sufficient to service debt at the minimum required DSCR. The debt quantum is derived from cashflows, not from asset values.

### 1.1 Iterative Sizing Process

1. **Start with project CAPEX** and the target debt/equity split (70/30 or 75/25)
2. **Calculate CFADS** for each year of the loan tenor
3. **Apply the target DSCR** (1.3x in base case) to CFADS to determine the maximum debt service supportable each year
4. **Sculpt the repayment profile** so that annual debt service does not exceed CFADS/1.3x in any year
5. **Check the resulting loan balance:** if the loan cannot be fully repaid within the target tenor (15 years) at the sculpted repayment profile, the debt quantum must be reduced
6. **Iterate until** all three conditions are met: minimum DSCR ≥ 1.3x; loan fully repaid within tenor; debt amount ≤ target % of CAPEX

---

## 2. CFADS — Definition and Calculation

**CFADS (Cashflow Available for Debt Service)** is the cash the project generates after paying all operating costs and taxes but before paying debt service. It is the numerator in the DSCR calculation.

```
CFADS = Revenue
      − Operating Costs (cash opex only — exclude depreciation)
      − Tax (current tax payable, not deferred)
      − Maintenance CAPEX (major overhaul costs not included in routine opex)
      − Change in Working Capital
```

**Note on carbon revenue:** Apply DFI haircut before including in CFADS for DSCR purposes:
```
CFADS (DFI view) = [Energy Revenue + Gate Fee Revenue + Haircut(50%) × Contracted Carbon Revenue]
                  − Cash Opex − Tax − Maintenance CAPEX − ΔWC
```

---

## 3. DSCR — Calculation and Interpretation

```
DSCR(Year) = CFADS(Year) / [Interest(Year) + Principal Repayment(Year)]
```

**Annual DSCR:** Calculated for each year of the loan life. Plotted as a DSCR profile over time.

**Minimum DSCR:** The lowest DSCR in any year during the loan life. This is the primary metric DFI lenders assess.

**Average DSCR:** Weighted average DSCR over loan life. Provides a summary picture of coverage across the full tenor.

### 3.1 DSCR Thresholds

| Case | Minimum DSCR Threshold | Meaning |
|---|---|---|
| Base case | ≥ 1.30x | Every NGN/USD 1.30 of CFADS covers NGN/USD 1.00 of debt service |
| Downside case | ≥ 1.10x | Minimum acceptable headroom under stress conditions |
| Stress case | > 1.00x | No event of default triggered (barely — lender may add triggers above 1.0x) |

A DSCR of exactly 1.0x means every dollar of cashflow goes to debt service — no cushion. DFIs never accept this.

### 3.2 DSCR Profile Shape

A typical DSCR profile for Nigerian waste methane projects:
- Years 1–3: Lower DSCR as plant ramps up and revenue builds
- Years 4–10: Peak DSCR (pioneer period tax holiday, full production)
- Years 11–15: Gradually declining DSCR as LFG resource declines (for LFG projects) or as pioneer period ends
- Debt is sized so the minimum DSCR (often Year 12–15 for declining LFG projects) does not fall below 1.3x

---

## 4. Debt Tenor and Grace Period

### 4.1 Tenor

DFI project finance loans for Nigerian infrastructure typically offer:
- IFC: 12–15 years (post-COD tenor; total tenor from financial close is 15–20 years)
- AfDB: 12–15 years
- AFC: 8–12 years
- Commercial banks (Nigerian): 5–7 years (if available — rare for this project type)

**For this pipeline:** Target 12–15 year post-COD loan tenor. This requires DFI lending — commercial Nigerian banks cannot provide this tenor.

### 4.2 Grace Period

During construction, only interest is paid (no principal). This is the grace period. Length:
- Equal to construction period (typically 18–30 months for these projects)
- Sometimes extended by 6 months post-COD to allow ramp-up

Interest during construction (IDC) accrues during the grace period and is either:
- Capitalised into the loan balance (added to principal) — more common; increases total debt
- Paid from equity or from a dedicated IDC reserve account

**In the model:** Model construction interest as capitalised IDC, adding it to the loan balance at COD. Then amortise the full loan balance (including IDC) over the loan tenor.

---

## 5. Debt Repayment Profiles

### 5.1 Annuity (Equal Total Payment)
Equal total debt service (interest + principal) each year. Principal payments start small and grow as interest component declines. Results in a flat DSCR profile if cashflows are flat — but LFG cashflows are declining, so annuity repayment leads to low DSCR in later years.

**Use when:** Cashflows are stable or growing (AD projects, WWTP projects).

### 5.2 Equal Principal Amortisation
Equal principal payment each year; interest declines over time. Total debt service is front-loaded. DSCR is lower in early years, higher in later years.

**Use when:** Cashflows are expected to grow faster than loan amortisation rate.

### 5.3 Sculpted Repayment (Recommended for LFG Projects)
Principal payments are sized so that CFADS / Debt Service = target DSCR in each year. As CFADS declines (declining LFG), principal repayments are also reduced — maintaining the DSCR constant.

```
Debt_Service(Year) = CFADS(Year) / Target_DSCR
Principal(Year) = Debt_Service(Year) − Interest(Year)
```

**Use when:** Cashflows have a declining profile (P1, P2, P3, P7). Sculpted repayment maximises debt capacity while maintaining DSCR compliance throughout the loan life.

---

## 6. Debt Service Reserve Account (DSRA)

DFI lenders require a DSRA — a cash reserve held in a pledged bank account, available to the lenders if the project misses a debt service payment.

**Size:** 6 months of next scheduled debt service (principal + interest). Funded at financial close from equity.

**Mechanics in the model:**
- At financial close: Equity funds DSRA = 6 months × annualised debt service
- During operations: DSRA is topped up after each debt service payment if it falls below minimum; topped up from excess cashflow before distributions to equity
- If DSCR < 1.0x in any period: draw on DSRA to make debt service payment; trigger a DSRA replenishment requirement
- DSRA balance is a balance sheet item; it is not opex or capex

**DSRA interest:** The DSRA earns interest at a low rate (typically SOFR flat or local bank deposit rate for NGN DSRA). This interest flows to the project accounts.

---

## 7. LLCR — Loan Life Coverage Ratio

LLCR provides a forward-looking view of debt coverage across the full remaining loan life:

```
LLCR(Year_t) = NPV(CFADS from Year_t to end of loan tenor, at discount rate) / Outstanding Debt(Year_t)
```

Where the discount rate is typically the loan interest rate.

DFI lenders use LLCR alongside DSCR:
- DSCR is backward-looking (last year's cashflows)
- LLCR is forward-looking (expected future cashflows)

Target LLCR ≥ 1.5x at all times during the loan life.

---

## 8. Covenants and Triggers

Standard DFI loan covenants for Nigerian waste methane projects:

| Covenant | Threshold | Consequence of Breach |
|---|---|---|
| Minimum DSCR | < 1.2x | Cash lock-up (no distributions to equity) |
| Cash lock-up DSCR | < 1.1x | Mandatory cash sweep to DSRA top-up + technical adviser review |
| Event of default DSCR | < 1.0x (after DSRA draw) | Acceleration of loan if not cured within 30 days |
| Maximum leverage (Debt/EBITDA) | > 5.0x | Notification; possible restriction on additional debt |
| DSRA minimum balance | < 6 months debt service | DSRA top-up required from next available cashflow |
| Project contracts (feedstock, offtake) | Material default or termination | Mandatory notification; cure period; event of default if not cured |
| Insurance | Material lapse in required coverage | Mandatory reinstatement; event of default if not cured in 30 days |
| Environmental/social | Material NESREA or IFC PS non-compliance | Notification; cure period; may trigger remediation plan |

---

## 9. Distribution Lock-Up

The cash waterfall is enforced through a distribution lock-up mechanism:

**Distributions to equity are only permitted if ALL of the following conditions are met:**
1. DSCR for the preceding 12 months ≥ 1.3x (test frequency: semi-annual)
2. DSCR for the next 12 months (projected) ≥ 1.3x
3. No event of default outstanding
4. DSRA is fully funded
5. All operating accounts are fully funded (operating reserve, major maintenance reserve)
6. No material environmental, social, or regulatory non-compliance outstanding

This distribution lock-up protects lenders by ensuring project cashflows are prioritised for debt service and reserves before equity distributions are made.

---

*Document version 1.0 — March 2026*
