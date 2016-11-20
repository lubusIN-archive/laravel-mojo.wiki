**How to retrieve the records & details using the helpers**

***

*All these methods(or helpers as we like to call it) returns you a laravel collection excluding a few which have the comments specifying what they return*

* Get all the payment records
```php
$details = Mojo::allPayments();
```

* Get all the payment records for a specific user
```php
$details = Mojo::allPaymentsFor($user);
```

* Get all the successful payments
```php
$details = Mojo::successfulPayments();
```

* Get all the failed payments
```php
$details = Mojo::failedPayments();
```

* Get your total income including instamojo's fees
```php
$details = Mojo::myAndMojosIncome(); // Returns the amount
```

* Get your total income excluding instamojo's fees
```php
$details = Mojo::myIncome(); // Returns the amount
```

* Get instamojo's total fees charged till now
```php
$details = Mojo::mojosIncome(); // Returns the amount 
```

* Get total refunds amount
```php
$details = Mojo::allRefunds();
```

* Get total refunds amount for a particular user
```php
$details = Mojo::allRefundsFor($user);
```


> Pablo Escobar isn't there in Narcos season 3 :(