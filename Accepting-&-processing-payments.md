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