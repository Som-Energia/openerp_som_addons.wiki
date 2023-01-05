 # Comptabilitat

* **AccountAccount**: Comptes comptables
  * **name**: Nom del compte comptable (p.ex. Capital Social)
  * **code**: Codi del compte comptable (p.ex. 100000000000)

* AccountMove: Assentaments
  * **name**: Nom del l'assentament (p.ex. 4558843)
  * **date**: Data de l'assentament (p.ex. 2023-01-05)
  * **state**: Estat de l'assentament [posted, draft, cancel]
  * **amount**: Import de l'assentament (p.ex. 28.58)
  * **partner_id**: FK a **ResPartner**
  * **journal_id**: FK a **AccountJournal**

* AccountMoveLine: Línies d'assentaments
  * **name**: Nom de la línia d'assentament (p.ex. 'Impuesto especial sobre la electricidad')
  * **date_maturity**: Data de la línia d'assentament (p.ex. 2023-01-05)
  * **debit**: Import de el deure (p.ex. 28.58)
  * **credit**: Import de l'haver (p.ex. 28.58)
  * **partner_id**: FK a **ResPartner**
  * **account_id**: FK a **AccountAccount**
  * **move_id**: FK a **AccountMove**

* AccountJournal: Diaris
  * **name**: Nom del diari (p.ex. Factures Energia)
  * **code**: Codi del diari (p.ex. ENERGIA)

* AccountPeriod: Període comptable
* PaymentOrder: Remeses de cobrament i pagament
* PaymentLine: Línies de remeses


# Factures

* AccountInvoice: Totes les factures
* AccountInvoiceLine: Línies de factura de totes les factures
* GiscedataFacturacioFactura: Factures d'energia
* GiscedataFacturacioFacturaLinies: Líníes de factures d'energia


# Proveïdors i Clients

* ResPartner: Totes les fitxes de persones
  * **name**: Nom de la persona (p.ex. Maria Garcia)
  * **vat**: DNI (p.ex. 47000000K)
