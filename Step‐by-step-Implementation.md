# Build a REST API With Laravel
```
eventy-backend/
├── app/                         # Main application code
│   ├── Http/                    # HTTP layer: controllers, requests, resources
│   │   ├── Controllers/         # Handles incoming requests
│   │   │   ├── Api/             # Versioned API controllers
│   │   │   │   └── V1/          # API v1 endpoints
│   │   │   │       ├── CustomerController.php   # Customer-related API actions
│   │   │   │       └── InvoiceController.php    # Invoice-related API actions
│   │   │   └── Controller.php   # Base controller class
│   │   ├── Requests/            # Form request validation classes
│   │   │   ├── StoreCustomerRequest.php         # Validation for storing a customer
│   │   │   ├── StoreInvoiceRequest.php          # Validation for storing an invoice
│   │   │   ├── UpdateCustomerRequest.php        # Validation for updating a customer
│   │   │   └── UpdateInvoiceRequest.php         # Validation for updating an invoice
│   │   └── Resources/           # API resource transformations
│   │       └── V1/              # Versioned API resources
│   │           ├── CustomerCollection.php      # Collection resource for multiple customers
│   │           ├── CustomerResource.php        # Single customer resource
│   │           ├── InvoiceCollection.php       # Collection resource for multiple invoices
│   │           └── InvoiceResource.php         # Single invoice resource
│   ├── Models/                   #  model classes representing database tables
│   ├── Policies/                 # Authorization logic for models
│   ├── Providers/                # Service providers for bootstrapping services
│   └── Services/                 # Application business logic and query services
│       └── V1/                   # Versioned services
│           └── CustomerQuery.php # Encapsulates customer-related database queries
```


## Filtering Data: 35:48
- Filtering is supported only for **GET** requests that return collections (e.g. _customers_, _invoices_).
- The filtering logic is reusable and centralized in a service class to avoid duplication as the API grows.
- Query-string syntax follows this pattern: `customers?postalCode[gt]=30000`
- Laravel automatically converts query strings like postalCode[gt]=30000 into arrays—no manual parsing is required.
- Although **postalCode** is a string, this example demonstrates the filtering mechanism conceptually.
1. in the **CustomerController.php**
```php
public function index(Request $request)
{
    $filter = new CustomerQuery();
    $queryItems = $filter->transform($request);

    if (count($queryItems) === 0) {
        return new CustomerCollection(Customer::paginate());
    }

    return new CustomerCollection(
        Customer::where($queryItems)->paginate()
    );
}
```
2. Service Class
- Create a versioned service directory:
```
app/Services/V1
```
- Add the reusable filtering logic in:
```
app/Services/V1/CustomerQuery.php
```

3. in the **CustomerQuery.php**
Fist rule of handling user input (query string )is "DONT TRUST". We  need to make sure that, whatever is in the filter `customers?postalCode[gt]=30000` is what we support. This requires the **CustomerQuery.php** class
```php
// we need access to the request
use illminate\Http\Request;

class CustomerQuery
{
    // set the allowed filters and operators
    protected $allowedParams = [
        'name' => ["eq"],
        'type' => ["eq"],
        'email' => ["eq"],  
        'address' => ["eq"],
        'city' => ["eq"],
        'state' => ["eq"],
        'posalcode' => ["eq", "gt", "lt"],
    ];
   // Map the field  -->  database columns
   protected $columnMap = [
        'name' => 'name',
        'type' => 'type',
        'email' => 'email',
        'address' => 'address',
        'city' => 'city',
        'state' => 'state',
        'postalcode' => 'postal_code',
    ];
   // Map the query Operators  -->  eloquent Operators
    protected $operatorMap = [
        "eq" => "=",
        "lt" => "<",
        "lte" => "<=",
        "gt" => ">",
        "gte" => ">=",
    ];
    // Function transorm the request query --> array passed to the eloquent
    public function transform(Request $request){
         $eloQuery = [];
         //iterate over safe params and set of allpwed operators
         foreach ($this->safeParms as $parm => $operators){
            // get value from query string
            $query =$request->query($parm);
            // if value doesnt exists for param
            if (!isset($query)){
                continue;
            }
            // get the column name for that query param
            $column = $this->columnMap[$parm] ?? $parm;
            // iterate over allowed operators for param
            foreach ($operators as $operator){
                // check if operator value exists in query string
                if(isset($query[$operator])){
                    $eloQuery[] = [
                        $column,
                        $this->operatorMap[$operator],
                        $query[$operator]
                    ];
                }
            }
        }
         return $eloQuery;
    }

}
```
4. Add the following to the class  **CustomerController.php** 
```php
use Illuminate\Http\Request; // For Request in the current namespace
use App\Services\V1\CustomerQuery;
```
5. Verify the result by writing `http://localhost:8080/api/v1/customers?postalCode[gt]=88864&type[eq]=B` in the URL.

> P.S: The query string in the URL is implicitly an "**AND**" Query , means that you cannot do "**OR**".

