# Verify price reconciliation

Use fictional data. Paste these two lines into the calculator.

```text
A,Valve,5,12,10
B,Seal,4,10,12
```

Expect $10 underbilled and $8 overbilled. Reporting only the $2 difference would hide a potential customer credit.

## Quantity validation

Change the first quantity to zero. Expect a positive whole unit validation message. Restore five units and set the first billed price to 12. Expect $0 underbilled and $8 overbilled.

[Review receipt discrepancies in the purchase order auditor](https://davidschweickart.github.io/schweickartequipment/projects/purchase-order-auditor/)
