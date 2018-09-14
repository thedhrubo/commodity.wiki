Welcome to the commodity wiki!
This phase is for making all the pricing difference ordering ascending and descending.  
For this reason we have to make some store procedure to fetch the data from tables and calculate them, after that return into controller by DESC ordering. Below is the details of all the functions : 

## 1.	Detailed_full_analysis() : 

This function is used for “Full Analysis” deviation calculation. This function generate a string by input value for passing into store procedure for calculation as like : “54,55,53,55|55,56,54,56|56,56,56,56|56,57,56,57”. Then create the query from model by depending on Commodity, difference and input value. After that a store procedure is called with all the parameter. Need to send the query into this Store procedure. SP will a temporary table to store the result and then calculate the deviation from that temporary table. After calculation SP will return the result rows.

Store procedure name is :  get_total_matching_diff_full();
Parameter required : '" . $query . "', $row, '" . $params . "',$page,150
$query = Generated query from model by : get_total_matching_diff_full_query();
$row = How many days are counting.
$params = input value string like : “54,55,53,55|55,56,54,56|56,56,56,56|56,57,56,57”.
$page = Current page number from pagination.
150 = This is number of rows showing into each page.

After that this SP will return all the rows by calculating deviation. And then showing them into v_list_analysis.php page.


## 2.	detailed_fifteenth_analysis_closePrice () : 

This function is used for “The 15 Matches” deviation calculation. This function generate a string by input value for passing into store procedure for calculation as like : “54,55,53,55|55,56,54,56|56,56,56,56|56,57,56,57”. After that a store procedure is called with all the parameter. No need to send the query into this Store procedure. SP will generate the query and  make a temporary table to store the result and then calculate the deviation from that temporary table. After calculation SP will return the result rows.
Store procedure name is :  sp_detailed_fifteenth_analysis_closePrice ();
Parameter required : '" . $postData['category_name'] . "', $row, '" . $params . "'," . $difference . ",$page,150
$postData['category_name'] = This is the commodity name.
$row = How many days are counting.
$params = input value string like : “54,55,53,55|55,56,54,56|56,56,56,56|56,57,56,57”.
$difference = This is difference , which entered by user.

$page = Current page number from pagination.
150 = This is number of rows showing into each page.

After that this SP will return all the rows by calculating deviation. And then showing them into v_list_analysis.php page.


## 3.	detailed_fifteenth_analysis_closePrice2ndPhase () :

This function is used for “The 15 Matches” deviation calculation. This function generate a string by input value for passing into store procedure for calculation as like : “54,55,53,55|55,56,54,56|56,56,56,56|56,57,56,57”. After that a store procedure is called with all the parameter. No need to send the query into this Store procedure. SP will generate the query and  make a temporary table to store the result and then calculate the deviation from that temporary table. After calculation SP will return the result rows.
Store procedure name is :  sp_getresult ();

Parameter required : '" . $postData['category_name'] . "', $row, '" . $params . "'," . $postData['difference_1']. ",”. $postData['difference_2'].”,$page,150
$postData['category_name'] = This is the commodity name.
$row = How many days are counting.
$params = input value string like : “54,55,53,55|55,56,54,56|56,56,56,56|56,57,56,57”.
$postData['difference_1'] = This is difference 1, which entered by user.
$postData['difference_2']  = This is difference 2, which entered by user.
$page = Current page number from pagination.
150 = This is number of rows showing into each page.

After that this SP will return all the rows by calculating deviation. And then showing them into v_list_analysis.php page.


## NOTE :  If user change the input day, then no need to change into store procedure.  All input will calculate dynamically for generate the $params and $query. Actually the Store procedure is fully dynamic so user don’t need to change anything into store procedure. Also, if user change the commodity then don’t need to change into store procedure.




