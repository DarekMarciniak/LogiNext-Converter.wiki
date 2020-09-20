### LogiNextDriver
Driver information. Manages and stores driver transactions in Dictionary. Calculates drivers total for each transaction type and stores them in public read-only properties

~~~ C#
        public List<LogiNextTransaction> Transactions {get { return transactionList; } }
        private List<LogiNextTransaction> transactionList;
~~~

* Main constructor takes two arguments - DriverID and Driver Name. Driver ID used as a main identificator of driver to make sure drivers with same name are separated
~~~ C#
        public LogiNextDriver(string driverID, string driverName)
        {
            DriverName = driverName;
            DriverID = driverID;
            transactionList = new List<LogiNextTransaction>();
        }
~~~

* Special constructor to create dummy 'Total' driver record which displays Total in summary
~~~ C#
       public LogiNextDriver(decimal cash, decimal card, decimal online, decimal totalDelivered, int orderCount, int orderCountOther, decimal totalOther, decimal totalOtherCOD)
        {
            //used to create Total in the driver summary;
            this.DriverName = "Total";
            this.cash = cash;
            this.card = card;
            this.online = online;
            this.totalDelivered = totalDelivered;
            this.orderCount = orderCount;
            this.orderCountOther = orderCountOther;
            this.totalOther = totalOther;
            this.totalOtherCOD = totalOtherCOD;
        }
~~~ 

* Transactions are added using public AddTransaction method, which applies logic to calculate total amounts per different type of transaction
~~~ C#
        public void AddTransaction(LogiNextTransaction newTransaction)
        {
            transactionList.Add(newTransaction);

            if (newTransaction.OrderStatus.Equals("Delivered", StringComparison.InvariantCultureIgnoreCase) || newTransaction.OrderStatus.Equals("Dostarczony", StringComparison.InvariantCultureIgnoreCase))
            {
                if (newTransaction.PaymentSubType.Equals("CASH", StringComparison.InvariantCultureIgnoreCase))
                {
                    cash += newTransaction.OrderValue;
                }
                else if (newTransaction.PaymentSubType.Equals("CARD_MANUAL", StringComparison.InvariantCultureIgnoreCase))
                {
                    card += newTransaction.OrderValue;
                }
                else if (newTransaction.PaymentSubType.Equals("COD OTHER", StringComparison.InvariantCultureIgnoreCase))
                {
                    totalOtherCOD += newTransaction.OrderValue;
                }
                else if (newTransaction.PaymentType.Equals("Prepaid", StringComparison.InvariantCultureIgnoreCase))
                {
                    online += newTransaction.OrderValue;
                }

                totalDelivered += newTransaction.OrderValue;
                orderCount++;
            }
            else
            {
                totalOther += newTransaction.OrderValue;
                orderCountOther++;
            }

        }
~~~
