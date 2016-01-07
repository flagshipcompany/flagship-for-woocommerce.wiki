## [HTTP API](https://codex.wordpress.org/HTTP_API) (request to remote URLs) ##
example
```php
$response = wp_remote_post( $url, array(
	'method' => 'POST',
	'timeout' => 45,
	'redirection' => 5,
	'httpversion' => '1.0',
	'blocking' => true,
	'headers' => array(),
	'body' => array( 'username' => 'bob', 'password' => '1234xyz' ),
	'cookies' => array()
    )
);

if ( is_wp_error( $response ) ) {
   $error_message = $response->get_error_message();
   echo "Something went wrong: $error_message";
} else {
   echo 'Response:<pre>';
   print_r( $response );
   echo '</pre>';
}
```

helper methods:
* [wp_remote_get](https://codex.wordpress.org/Function_Reference/wp_remote_get)() - Retrieves a URL using the GET HTTP method.
* [wp_remote_post](https://codex.wordpress.org/Function_Reference/wp_remote_post)() - Retrieves a URL using the POST HTTP method.
* [wp_remote_head](https://codex.wordpress.org/Function_Reference/wp_remote_head)() - Retrieves a URL using the HEAD HTTP method.
* [wp_remote_request](https://codex.wordpress.org/Function_Reference/wp_remote_request)() - Retrieves a URL using either the default GET or a custom HTTP method (should be caps) that you specify.

json response example:
```php
$url      = 'http://example.org/api';
$response = wp_remote_get( esc_url_raw( $url ) );

$api_response = json_decode( wp_remote_retrieve_body( $response ), true );
```

*** [esc_url_raw](https://codex.wordpress.org/Function_Reference/esc_url_raw)

other helper functions:

* wp_remote_retrieve_body() - Retrieves just the body from the response.
* wp_remote_retrieve_header() - Gives you a single HTTP header based on name from the response.
* wp_remote_retrieve_headers() - Returns all of the HTTP headers in an array for processing.
* wp_remote_retrieve_response_code() - Gives you the number for the HTTP response. This should be 200, but could be 4xx or even 3xx on failure.
* wp_remote_retrieve_response_message() - Returns the response message based on the response code.