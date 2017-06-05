Welcome to the l10n-thailand wiki!

Here are initial list of what should be included in Thai Localization. The list will be expand as we go.

### Processes
- Split Quotation and Order
  > DONE with sale_isolated_quotation, purchase_isolated_quotation
- PR which no need Supplier name and price then can create many RfQ to many Suppliers
  > This can be achieved with purchase_request module.
- Customer Billing
- Customer/Supplier payment - Multi-Payment differences
- Customer Cheque clearing (Bank Receipt)
  > Possible with account_check_deposit
- Supplier Cheque Register (Cheque number match with Supplier Payment) (similar to account_check_deposit)
- Bank Statement matching with 'Bank Journal' from any documents ???

### Taxes
- VAT - Tax detail past 6 months
- Undue VAT: Clear Undue to Due VAT
  > May be possible with Odoo's account_tax_cash_basis, but need more extension to cover cases
  - 1 invoice - 1 payment - 1 Tax Invoice Detail
  - 1 invoice - 1 payment - n Tax Invoice Detail
  - n invoices - 1 payment - 1 Tax Invoice Detail
  - n invoices - 1 payment - n Tax Invoice Detail
  - n invoices - 1 payment - n-x Tax Invoice Detail
- WHT fix rate
- WHT progressive rate
- Reports
  - Input VAT report (monthly)
  - Output VAT report (monthly)
  - WHT certificate (monthly)
  - WHT certificate (annual)

### Misc
- Thailand sample CoA for different kind of business
  > Accounting hierarchy report example, https://github.com/OCA/l10n-spain/pull/480/files
- Doctype Sequence, Base on Document Type, not Journal
- Stock management
- Stock bin card
- Stock movement report with cost (Quantity - Unit Price - Amount) according to inventory policy.
- Fixed Assets
- Fixed Assets tag (number) genearation
- Fixed Assets Registration
- Thai Accounting standard report
  - General ledger: Able to select by account, many accounts but not all.
  - Partner reports: Able to select by partner, many partner but not all.
- Financial statements same as Multi purpose financial report.
- Thai Addresses (master data of District, Township, Province, etc.)
  > DONE, l10n_th_address
- Thai holidays (for better due date calculation)
- Thai Amount to Text


