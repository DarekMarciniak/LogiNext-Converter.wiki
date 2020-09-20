### MainWindow logic implementation

* Button click event runs ParseCSV method in a Task. When task is finished, calculate totals method is used on the LogiNextSummary object and it's driver list is assigned as a data source to Summary Data Grid UI element

~~~ C#
private void Button_Click(object sender, RoutedEventArgs e)
        {
            try
            {
                string filePath = FileDialogs.OpenFileDialog();
                if (filePath == string.Empty) return;

                dgSummary.ItemsSource = null;
                dgTransactions.ItemsSource = null;

                Task<bool>[] tasks = new Task<bool>[1];

                tasks[0] = Task.Factory.StartNew(() => ParseCSV(filePath));
                Task.WaitAll(tasks);

                lnSummary.CalculateTotals();
                dgSummary.ItemsSource = lnSummary.DriverList;
                dgTransactions.ItemsSource = null;
            }
            catch (Exception ex)
            {
                MessageBox.Show("Error: " + ex.Message, "Exception", MessageBoxButton.OK, MessageBoxImage.Error);
            }
        }
~~~

* ParseCSV method is responsible for creation of LogiNextParser object, and running the file parser method
~~~ C#
        private bool ParseCSV(string filePath)
        {
            try
            {
                LogiNextParser lnp = new LogiNextParser();
                lnSummary = lnp.ParseLogiNextCSV(filePath);
                
                return true;
            }
            catch (Exception ex)
            {
                MessageBox.Show("Error: " + ex.Message, "Exception", MessageBoxButton.OK, MessageBoxImage.Error);
                return false;
            }
        }
~~~

* MouseDown event on Summary Data Grid handles mouse click on driver record, and displays all driver transactions in the Transactions Data Grid
~~~ C#
private void DgSummary_MouseDown(object sender, MouseButtonEventArgs e)
        {
            try
            {
                DataGridRow dr = (DataGridRow)sender;
                if (dr == null)
                {
                    e.Handled = true;
                    return;
                }

                LogiNextDriver lnd = (LogiNextDriver)dr.Item;
                dgTransactions.ItemsSource = lnd.Transactions;
            }
            catch (Exception ex)
            {
                MessageBox.Show("Error: " + ex.Message, "Exception", MessageBoxButton.OK, MessageBoxImage.Error);
            }
  
        }
~~~

* LoadingRow event of Summary Data Grid handles formatting of last row with totals - font is set to Bold
~~~ C#
        private void DgSummary_LoadingRow(object sender, DataGridRowEventArgs e)
        {
            int index = dgSummary.Items.IndexOf(e.Row.DataContext);
            if (index == dgSummary.Items.Count -1)
            {
                e.Row.FontWeight = FontWeights.Bold;
            }
        }
~~~