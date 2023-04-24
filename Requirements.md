# Functional Requirements

* **FR-01 - Credit transaction**

  * **FR-01.01 - Enter amount**
    - Seller will enter a amount. It MUST BE positive decimal value.

* **FR-02 - Debit transaction**

  * **FR-02.01 - Enter amount**
    - Seller will enter a amount. It MUST BE positive decimal value.

  * **FR-02.03 - Convert negative value**
    - System will MUST convert amount value to a negative value.

  * **FR-02.04 - Ensuring the daily balance**
    - System will MUST ensure that the sum of daily transactions is greater than zero.
    - System will MUST DENY debit transactions that don't ensures these requirements.
    
 * **FR-03 - Extract Daily Balance**
    - System MUST extracts the daily balances to load in a Data Warehouse at a configured time.
    
# Non-Functional Requirements

* **NFR-01 - Date**
 