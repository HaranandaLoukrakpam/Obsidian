# [[Finance and Banking]]

[[Finance and Banking]] encompasses the management, creation, allocation, and regulation of money, credit, investments, and financial risk across individuals, corporations, and financial institutions.

## Core Domains

* **[[Banking]]:** Financial intermediation between savers (depositors) and borrowers through deposit-taking, credit creation, payment settlement, and liquidity management.
  * **[[Commercial Banking]]:** Retail deposits, consumer mortgages, business loans, and treasury services.
  * **[[Investment Banking]]:** Capital raising ([[Initial Public Offering]] / IPO, debt issuance), [[Mergers and Acquisitions]] (M&A) advisory, and market making.
  * **[[Central Banking]]:** Monetary policy execution, interest rate setting, currency issuance, and lender-of-last-resort stability (e.g., [[Reserve Bank of India]], [[Federal Reserve]]).
* **[[Corporate Finance]]:** Capital structure optimization (debt vs. equity), [[Capital Budgeting]], and working capital management to maximize shareholder value.
* **[[Capital Markets]] & [[Asset Management]]:** Trading and valuation of [[Equities]], [[Fixed Income]] (bonds), [[Derivatives]], and commodities across primary and secondary markets.
* **[[Risk Management]] & [[Quantitative Finance]]:** Pricing financial instruments and hedging market, credit, liquidity, and operational risks using stochastic calculus and statistical modeling.

## Foundational Formulations

* **[[Time Value of Money]] (TVM) & [[Net Present Value]] (NPV):** Discounts future cash flows $CF_t$ at discount rate $r$ against initial outlay $CF_0$:
  $$\text{NPV} = \sum_{t=1}^{T} \frac{CF_t}{(1 + r)^t} - CF_0$$
* **[[Compound Interest]]:** Accumulates principal $P$ at annual nominal rate $r$ compounded $n$ times per year over $t$ years:
  $$A = P \left(1 + \frac{r}{n}\right)^{nt}$$
* **[[Capital Asset Pricing Model]] (CAPM):** Computes expected asset return $\mathbb{E}[R_i]$ from the risk-free rate $R_f$, systematic sensitivity $\beta_i$, and market return $\mathbb{E}[R_m]$:
  $$\mathbb{E}[R_i] = R_f + \beta_i \big(\mathbb{E}[R_m] - R_f\big)$$
* **[[Weighted Average Cost of Capital]] (WACC):** Blends after-tax cost of debt $R_d(1 - T_c)$ and cost of equity $R_e$:
  $$\text{WACC} = \frac{E}{V} R_e + \frac{D}{V} R_d (1 - T_c), \quad V = E + D$$
* **[[Fractional-Reserve Banking]] (Money Multiplier):** Theoretical maximum deposit expansion under reserve requirement ratio $rr$:
  $$m = \frac{1}{rr}$$
* **[[Value at Risk]] (VaR):** Estimates maximum portfolio loss $L$ over a target horizon at confidence level $\alpha \in (0, 1)$:
  $$\text{VaR}_{\alpha} = \inf \{ l \in \mathbb{R} : P(L > l) \le 1 - \alpha \}$$

## Regulatory & Infrastructure Systems

* **Prudential Regulation:** [[Basel Accords]] ([[Basel III]]) enforcing [[Capital Adequacy Ratio]] (CAR) and [[Liquidity Coverage Ratio]] (LCR) buffers against insolvency.
* **Payment & Settlement Rails:** [[SWIFT]], [[RTGS]], [[NEFT]], and [[Unified Payments Interface]] (UPI) for real-time interbank and retail clearing.
* **[[FinTech]] & Quantitative Stack:** Algorithmic trading, credit scoring via [[Machine Learning]], [[Blockchain]] settlement ledgers, and [[Python]] quantitative libraries ([[NumPy]], [[Pandas]], [[QuantLib]]).

## Boundaries

* **[[Finance]] vs. [[Economics]]:** [[Economics]] studies the production, distribution, and consumption of goods and macroeconomic policy at an aggregate societal level, whereas [[Finance]] focuses specifically on asset pricing, cash flow allocation, capital markets, and risk management over time.
* **[[Finance]] vs. [[Accounting]]:** [[Accounting]] records and audits historical financial transactions under standardized reporting rules ([[GAAP]], [[IFRS]]), whereas [[Finance]] uses those statements to make forward-looking valuation and investment decisions.