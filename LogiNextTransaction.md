### LogiNextTransaction
* InitializeIndexDictionary stores column sequence / index configuration. Column index is 0 based
~~~ C#
private void InitializeIndexDictionary()
        {
            indexDictionary = new Dictionary<string, int>();
            indexDictionary.Add("OrderNumber", 1);
            indexDictionary.Add("Destination", 6);
            indexDictionary.Add("OrderStatus", 27);
            indexDictionary.Add("OrderDate", 13);
            indexDictionary.Add("PaymentType", 16);
            indexDictionary.Add("OrderValue", 17);
            indexDictionary.Add("PlannedCashAtDelivery", 20);
            indexDictionary.Add("ActualCashAtDelivery", 21);
            indexDictionary.Add("PaymentSubType", 22);
            indexDictionary.Add("TransactionID", 23);
            indexDictionary.Add("Driver", 30);
            indexDictionary.Add("DriverID", 30);
            indexDictionary.Add("TripNumber", 34);
        }
~~~
* Object constructor takes array of field values from one line of csv file, and assigns it to LogiNextTransaction read only properties. Values are normalized (removing input file artifacts like =( or superfluous ") using NormalizeFieldValue(string fieldValue)
~~~ C#
public LogiNextTransaction(string[] csvLineFields)
        {
            InitializeIndexDictionary();

            OrderNumber = NormalizeFieldValue(csvLineFields[indexDictionary["OrderNumber"]]);
            Destination = NormalizeFieldValue(csvLineFields[indexDictionary["Destination"]]);
            OrderStatus = NormalizeFieldValue(csvLineFields[indexDictionary["OrderStatus"]]);
            OrderDate = NormalizeFieldValue(csvLineFields[indexDictionary["OrderDate"]]);
            PaymentType = NormalizeFieldValue(csvLineFields[indexDictionary["PaymentType"]]);
            actualCashAtDeliveryParsed = NormalizeFieldValue(csvLineFields[indexDictionary["ActualCashAtDelivery"]]);
            plannedCashAtDeliveryParsed = NormalizeFieldValue(csvLineFields[indexDictionary["PlannedCashAtDelivery"]]);
            orderValueParsed = NormalizeFieldValue(csvLineFields[indexDictionary["OrderValue"]]);
            PaymentSubType = NormalizeFieldValue(csvLineFields[indexDictionary["PaymentSubType"]]);
            TransactionID = NormalizeFieldValue(csvLineFields[indexDictionary["TransactionID"]]);
            DriverName = NormalizeFieldValue(csvLineFields[indexDictionary["Driver"]]);
            DriverID = NormalizeFieldValue(csvLineFields[indexDictionary["DriverID"]]);
            TripNumber = NormalizeFieldValue(csvLineFields[indexDictionary["TripNumber"]]);

            if (PaymentType.Equals("COD", StringComparison.InvariantCultureIgnoreCase) &&  (!PaymentSubType.Equals( "CASH", StringComparison.InvariantCultureIgnoreCase)
                && !PaymentSubType.Equals("CARD_MANUAL", StringComparison.InvariantCultureIgnoreCase))) PaymentSubType = "COD OTHER";

            if (actualCashAtDeliveryParsed == "" || actualCashAtDeliveryParsed == "-") actualCashAtDeliveryParsed = "0";
            if (plannedCashAtDeliveryParsed == "" || plannedCashAtDeliveryParsed == "-") plannedCashAtDeliveryParsed = "0";
            if (orderValueParsed == "" || orderValueParsed == "-") orderValueParsed = "0";
         
            ActualCashAtDelivery = Convert.ToDecimal(actualCashAtDeliveryParsed, System.Globalization.CultureInfo.InvariantCulture);
            PlannedCashAtDelivery = Convert.ToDecimal(plannedCashAtDeliveryParsed, System.Globalization.CultureInfo.InvariantCulture);
            OrderValue = Convert.ToDecimal(orderValueParsed, System.Globalization.CultureInfo.InvariantCulture);

        }
~~~

~~~ C#
        private string NormalizeFieldValue(string fieldValue)
        {
            if (fieldValue.StartsWith(@"""") && fieldValue.EndsWith(@""""))
            {
                return fieldValue.Substring(1, fieldValue.Length - 2);
            }

            if (fieldValue.StartsWith(@"=(""") & fieldValue.EndsWith(@""")"))
            {
                return fieldValue.Substring(3, fieldValue.Length - 5);
            }

            return fieldValue;
        }
~~~