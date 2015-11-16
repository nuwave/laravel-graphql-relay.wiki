## More Documentation Coming...

Facebook Relay [Documentation](https://facebook.github.io/relay/docs/graphql-connections.html#content)

Facebook GraphQL [Spec](https://facebook.github.io/relay/graphql/connections.htm)

To create a connection on a type, just add a ```connections``` method. We need to pass back an object that [implements the ```Illuminate\Contract\Pagination\LengthAwarePaginator``` interface](http://laravel.com/api/5.1/Illuminate/Contracts/Pagination/LengthAwarePaginator.html). In this example, we'll add it to our CustomerType we created in the Object Identification section.

*Tip: Take a look at the [Eager Loading](https://github.com/Folkloreatelier/laravel-graphql#eager-loading-relationships) section for [laravel-graphql](https://github.com/Folkloreatelier/laravel-graphql) and use it in your query if it makes sense for your application.*

Example:

```php
<?php
// ...
use Illuminate\Pagination\LengthAwarePaginator;

class CustomerType extends RelayType
{
    // ...

    /**
     * List of related connections.
     *
     * @return array
     */
    public function connections()
    {
        return [
            'orders' => [
                'type' => Type::listOf(GraphQL::type('order')),
                'description' => 'Customer orders.',
                'resolve' => function ($customer, $args, ResolveInfo $info) {
                    // Note: This is just an example. This type of resolve functionality may not make sense for your 
                    // application so just use what works best for you. However, you will need to pass back an object
                    // that implements the LengthAwarePaginator as mentioned above in order for it to work with the
                    // Relay connections spec.
                    $orders = $collection->orders;

                    if (isset($args['first'])) {
                        $total = $orders->count();
                        $first = $args['first'];
                        // decodeCursor is a helper function that can be used to 
                        // decode the cursor from the Relay query.
                        $after = $this->decodeCursor($args);
                        $currentPage = $first && $after ? floor(($first + $after) / $first) : 1;

                        return new LengthAwarePaginator(
                            $orders->slice($after)->take($first),
                            $total,
                            $first,
                            $currentPage
                        );
                    }

                    return $orders;
                }
            ]
        ];
    }
}

```