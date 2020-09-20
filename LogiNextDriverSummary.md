### LogiNextDriverSummary
Summary information for all drivers. Stores all drivers in private dictionary, as well as public DriverList which is used as a data source for Data Grid in user interface. Implements logic to create drivers and add transactions. Calculates totals for all drivers. Provides totals in read-only properites.

* Constructor not implementing any logic.
~~~ C#
     public LogiNextDriverSummary()
        {

        }
~~~

* AddTransaction implements logic of creating new driver object, accessing already created driver object, and adding transaction record to them
~~~ C#
        public void AddTransaction(LogiNextTransaction transaction)
        {
            if (!driverDict.ContainsKey(transaction.DriverID))
            {
                LogiNextDriver newDriver = new LogiNextDriver(transaction.DriverID, transaction.DriverName);
                driverDict.Add(newDriver.DriverID, newDriver);
                driverList.Add(newDriver);
            }

            driverDict[transaction.DriverName].AddTransaction(transaction);
  
        }
~~~

* CalculateTotals is used to calculate total amounts for all transactions when full input file is parsed. Special 'Total' driver object is created at the end, to display summary total for drivers
~~~ C#
        public void CalculateTotals()
        {
            foreach (LogiNextDriver driver in driverList)
            {
                AddToTotals(driver);
            }
            LogiNextDriver totalDriver = new LogiNextDriver(cashTotal, cardTotal, onlineTotal, totalCODDelivered, orderCountTotal, otherOrderCountTotal, otherTotal, otherCodTotal);
            driverList.Add(totalDriver);
        }
~~~