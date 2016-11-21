* Continuing from the last point of the above section , when the form posts to a controller method with the "payment_id" against which it wants to process the refund , so in that method you can do
```php
$refund_details = Mojo::refund($payment_id,$type,$reason);
```

* Payment_id has been explained above , $type will be the value of the selected option while the $reason could be the description part of that value or for 'other' you could pass in the text from a textarea or text input

* This will then process the event and will give you a laravel collection containing the details and will also create a database record in the mojo_refund_details table on its own

> Documentation for how to access or retrieve those records hover to the [next page](https://github.com/lubusIN/laravel-mojo/wiki/Retrieving-the-records)