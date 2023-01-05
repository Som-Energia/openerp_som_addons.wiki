 # Comptabilitat

* **AccountAccount**: Comptes comptables
  * **name**: Nom del compte comptable (p.ex. Capital Social)
  * **code**: Codi del compte comptable (p.ex. 100000000000)

* **AccountMove**: Assentaments
  * **name**: Nom del l'assentament (p.ex. 4558843)
  * **date**: Data de l'assentament (p.ex. 2023-01-05)
  * **state**: Estat de l'assentament [posted, draft, cancel]
  * **amount**: Import de l'assentament (p.ex. 28.58)
  * **partner_id**: FK a **ResPartner**
  * **journal_id**: FK a **AccountJournal**

* **AccountMoveLine**: Línies d'assentaments
  * **name**: Nom de la línia d'assentament (p.ex. 'Impuesto especial sobre la electricidad')
  * **date_maturity**: Data de la línia d'assentament (p.ex. 2023-01-05)
  * **debit**: Import de el deure (p.ex. 28.58)
  * **credit**: Import de l'haver (p.ex. 28.58)
  * **partner_id**: FK a **ResPartner**
  * **account_id**: FK a **AccountAccount**
  * **move_id**: FK a **AccountMove**

* **AccountJournal**: Diaris comptables
  * **name**: Nom del diari (p.ex. Factures Energia)
  * **code**: Codi del diari (p.ex. ENERGIA)

* **AccountPeriod**: Període comptable
  * **name**: Nom del Període comptable (p.ex. 12/2022)
  * **code**: Codi del Període comptable (p.ex. 12/2022)
  * **date_start**: Data d'inici del període comptable (p.ex. 2022-12-01)
  * **date_end**: Data final del període comptable (p.ex. 2022-12-31)

* **PaymentOrder**: Remeses de cobrament i pagament
  * **name**: Nom de la remesa (p.ex. '2022/498')
  * **state**: Estat de la remesa [done, draft, cancel]
  * **date_created**: Data creació de la remesa (p.ex. '2022-01-29')
  * **date_done**: Data pagament de la remesa (p.ex. '2022-02-05')
  * **period_id**: FK a **AccountPeriod**

* **PaymentLine**: Línies de remeses
  * **name**: Nom de la remesa (p.ex. '1183326')
  * **state**: Estat de la remesa [normal, cancel]
  * **bank_id**:  FK a **ResPartnerBank**
  * **partner_id**: FK a **ResPartner**
  * **move_line_id**: FK a **AccountMoveLine**
  * **order_id**: FK a **PaymentOrder**
  * **ml_inv_ref**: FK a **AccountInvoice**

# Factures

* **AccountInvoice**: Totes les factures
  * **number**: Número de factura (p.ex 'FE00239409')
  * **date_invoice**: Data de la factura (p.ex '2022-12-22')
  * **state**: Estat de la factura ['draft', 'open', 'paid]
  * **type**: Tipus de factura, in_invoice és factura de proveïdor i out_invoice factura de client ['in_invoice', 'out_invoice']
  * **period_id**: FK a **AccountPeriod**
  * **partner_id**: FK a **ResPartner**

* **AccountInvoiceLine**: Línies de factura de totes les factures
  * **name**: Nom de la línia de la factura (p.ex 'ALQ Equipo Media')
  * **price_subtotal**: Total de la línia (p.ex 0.74)
  * **price_unit**: Preu unitari (p.ex 0.025667)
  * **quantity**: Quantitat (p.ex 29.0)
  * **invoice_id**: FK a **AccountInvoice**
  * **account_id**: FK a **AccountAccount**


# Proveïdors i Clients

* **ResPartner**: Totes les fitxes de persones
  * **name**: Nom de la persona (p.ex. Maria Garcia)
  * **vat**: DNI (p.ex. 47000000K)
