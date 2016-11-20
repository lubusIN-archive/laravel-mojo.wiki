**Before starting of with implementaion , you should achieve the following (you might have already)**
* Publish & Fill in all the configuration details in the config file (laravelmojo.php) in your config directory
* Publish & Run the migrations for this package
* Make sure when you go in production env , change the Key, token & subdomain in the config file to instamojo's production values
* Add the following at the top of every controller in which you want to use the package methods
```php
use Lubus\Mojo\Mojo;
```

***

**Completed the steps above, so lets begin**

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
These 3 parameters are compulsory at instamojo's end so you should pass them in the specified order
1. $user = The user object , you cant get this easily by Auth::user();
2. $amount = The amount to be paid
3. $purpose = Purpose of payment , could be constants defined at your end like a string "purchase"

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

**Showing customer his all transaction details on a index page like "My Tansactions/Orders"**

* In the controller method that returns the view for that index page you can do
```php
$details = Mojo::allTransactionsFor($user);
```

* This gives you a laravel collection 