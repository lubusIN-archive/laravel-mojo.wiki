###Prerequisites

* Curl needs to be installed & enabled for using this package , high chances are that you will already have the same but make sure to cross check

* Execute all the steps in the [installation guide](https://github.com/lubusIN/laravel-mojo/blob/master/README.md#installation)

* Publish & Fill in all the configuration details in the config file (laravelmojo.php) in your config directory

* Publish & Run the migrations for this package

* Make sure when you launch your app in the production environment , change the Key, token & subdomain in the config file to instamojo's production values

* This page explains the implementation , for how to access the details stored , head on to the next page [Retrieving the records](https://github.com/lubusIN/laravel-mojo/wiki/Retrieving-the-records)

* Add the following at the top of every controller in which you want to use the package methods
```php
use Lubus\Mojo\Mojo;
```

* Since users phone number is required , the package assumes you have added it in the users table and the same is available in the "$users" collection/object/instance whatever you term it for your understanding. Since its a single extra field other then the default in the laravel users migration , we are expecting you to add it in the same and not pass it as a different parameter. Thanks for bearing with us :)

* If you want use the 2 models for the tables created with the shipped migrations make sure to use them at the top as follows 
```php
use Lubus\Mojo\Models\MojoPaymentDetails;
use Lubus\Mojo\Models\MojoRefundDetails;
```

***

###Completed the steps above, so lets begin

* So our user has made it to the checkout page with his product , now he selects Instamojo & clicks the "Proceed to payment" button.
* That should trigger a POST request to a route so you define the route , controller & its method for that route.
* Make sure to add this at the top of the controller
```php
use Lubus\Mojo\Mojo;
```

* In that controller method you can use
```php
$payment_page = Mojo::go($user,$amount,$purpose);
```

* These 3 parameters are compulsory at instamojo's end so you should pass them in the specified order
      
      * NOTE : PHONE NUMBER SHOULD BE IN THE USERS OBJECT YOU ARE PASSING 
      * user : The user object , you cant get this easily by Auth::user()
      * amount : The amount to be paid
      * purpose : Purpose of payment , could be constants defined at your end like a string "purchase"

* That returns you the URL of the Instamojo's payment page so on the next line you could do
```php
return redirect($payment_page);
```

* After successful payment , instamojo will redirect the customer to the "redirect_url" you specified in the config file of the package. So make sure you have the route added for the url pointing it to a controller method

* The route should accept to optional parameters as instamojo appends the payment & request id in that route , so your route may look something like this
```php
Route::get('/yourRoute/{payment_id?}/{request_id}','SomeController@methodName');
```

* In that method (in this example that "methodName" method in "SomeController") you can do
```php
$details = Mojo::done();
```

* It returns you the details as a laravel collection & creates the transaction record in the migrated table 'mojo_transaction_details'


***

###Showing customer his all transaction details on a index page like "My Tansactions/Orders"

* In the controller method that returns the view for that index page you can do
```php
$details = Mojo::allTransactionsFor($user);
```

* This gives you a laravel collection so you can render it in your view file in a foreach loop (maybe! as you need)

* In that 'details' collection you will get a key "payment_id" , we advise you to store that in a hidden field for each detail i.e each record of a order , because if a customer clicks on the REFUND button for a particular detail/Order , then the form posting will pass that 'payment_id' in the request object and that 'payment_id' is compulsory needed to process the REFUND

* Also when the customer selects the reason for refund from the dropdown , make sure the dropdown options has the following values as it is specified by Instamojo : 

     * RFD: Duplicate/delayed payment.
     * TNR: Product/service no longer available.
     * QFL: Customer not satisfied.
     * QNR: Product lost/damaged.
     * EWN: Digital download issue.
     * TAN: Event was canceled/changed.
     * PTH: Problem not described above.

***

###Refunds

* Continuing from the last point of the above section , when the form posts to a controller method with the "payment_id" against which it wants to process the refund , so in that method you can do
```php
$refund_details = Mojo::refund($payment_id,$type,$reason);
```

* Payment_id has been explained above , $type will be the value of the selected option while the $reason could be the description part of that value or for 'other' you could pass in the text from a textarea or text input

* This will then process the event and will give you a laravel collection containing the details and will also create a database record in the mojo_refund_details table on its own

> Documentation for how to access or retrieve those records hover to the [next page](https://github.com/lubusIN/laravel-mojo/wiki/Retrieving-the-records)