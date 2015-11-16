## More Documentation Coming

Facebook Relay [Documentation](https://facebook.github.io/relay/docs/graphql-mutations.html#content)

Facebook GraphQL [Spec](https://facebook.github.io/relay/graphql/mutations.htm)

To perform a mutation on a query, create a mutation class that extends ```Nuwave\Relay\Mutations\MutationWithClientId``` and implements the methods in the example below.

Example:

```php
<?php

namespace App\GraphQL\Mutations;

use GraphQL;
use App\Models\Customer;
use GraphQL\Type\Definition\Type;
use GraphQL\Type\Definition\ResolveInfo;
use GraphQL\Type\Definition\InputObjectType;
use Nuwave\Relay\Mutations\MutationWithClientId;

class UpdateCustomerEmail extends MutationWithClientId
{
    /**
     * Name of mutation.
     *
     * @return string
     */
    protected function name()
    {
        return 'updateCustomerEmail';
    }

    /**
     * Available input fields for mutation.
     *
     * @return array
     */
    public function inputFields()
    {
        return [
            'id' => [
                'name' => 'id',
                'type' => Type::nonNull(Type::string()),
                'rules' => ['required', 'exists:customers'] // Optional
            ],
            'email' => [
                'name' => 'email',
                'type' => Type::nonNull(Type::string()),
            ]
        ];
    }

    /**
     * Validation rules for mutation.
     * Note: This is optional. You can also place rules on
     * your input fields
     *
     * @return array
     */
    public function rules()
    {
        return [
            'email' => 'required|email'
        ];
    }

    /**
     * Fields that will be sent back to client.
     *
     * @return array
     */
    protected function outputFields()
    {
        return [
            'customer' => [
                'type' => GraphQL::type('customer'),
                'resolve' => function ($payload) {
                    $customer = Customer::find($payload['id']);

                    return $customer;
                }
            ]
        ];
    }

    /**
     * Perform data mutation.
     *
     * @param  array       $input
     * @param  ResolveInfo $info
     * @return array
     */
    protected function mutateAndGetPayload(array $input, ResolveInfo $info)
    {
        $customer = Customer::find($input['id']);
        $customer->email = $input['email'];
        $customer->save();

        return ['id' => $input['id']];
    }
}

```