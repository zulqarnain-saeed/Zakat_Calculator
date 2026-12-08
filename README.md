# Zakat Calculator

A console-based C++ learning project that calculates net wealth, compares it with a gold-based Nisab threshold and displays a 2.5% Zakat calculation when the threshold is met.

## How it works

1. Enter assets such as cash, investments, gold, silver and business stock.
2. Enter liabilities such as outstanding debts, unpaid wages and immediate bills.
3. Enter a **gold price per gram manually**.
4. The program calculates net assets = total assets minus total liabilities.
5. The program compares net assets with the value of **87.48 grams of gold** based on the price entered.
6. If the threshold is met, it calculates 2.5% of net assets and displays the remaining balance.

## Technology

C++ console input/output, functions, arithmetic and conditional logic. There are no external APIs or live market-price integrations.

## Build and run

```bash
g++ -std=c++11 "Zakat calculator.cpp" -o zakat-calculator
./zakat-calculator
```

On Windows, run `zakat-calculator.exe`.

## Limitations

- The application does **not** fetch current gold prices. The user must supply the price.
- Threshold examples printed by the program are illustrative; calculations use the entered gold price.
- This is a simplified educational calculation, not a comprehensive religious or financial determination. Consult an appropriate qualified source for personal obligations.

## Files

- [Zakat calculator.cpp](./Zakat%20calculator.cpp) — source code
- [Zakat Calculator.docx](./Zakat%20Calculator.docx) — project documentation
