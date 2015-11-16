## More Documentation Coming...

Facebook Relay [Documentation](https://facebook.github.io/relay/docs/graphql-object-identification.html#content)

Facebook GraphQL [Spec](https://facebook.github.io/relay/graphql/objectidentification.htm)

To implement a GraphQL Type that adheres to the Relay Object Identification spec, make sure your type extends ```Nuwave\Relay\Types\RelayType``` and implements the ```resolveById``` and ```relayFields``` methods.

Example:

```php
<?php

namespace App\GraphQL\Types;

use GraphQL;
use GraphQL\Type\Definition\Type;
use Nuwave\Relay\Types\RelayType;
use GraphQL\Type\Definition\ResolveInfo;

class CustomerType extends RelayType
{
    /**
     * Attributes of Type.
     *
     * @var array
     */
    protected $attributes = [
        'name' => 'Customer',
        'description' => 'A Customer model.',
    ];

    /**
     * Get customer by id.
     *
     * When the root 'node' query is called, it will use this method
     * to resolve the type by providing the id.
     *
     * @param  string $id
     * @return Customer
     */
    public function resolveById($id)
    {
        return Customer::find($id);
    }

    /**
     * Available fields of Type.
     *
     * @return array
     */
    public function relayFields()
    {
        return [
            // Note: You may omit the id field as it will be overwritten to adhere to
            // the NodeInterface
            'id' => [
                'type' => Type::nonNull(Type::id()),
                'description' => 'ID of the customer.'
            ],
            'email' => [
                'type' => Type::string(),
                'description' => 'Email address of customer.'
            ]
        ];
    }
}

```