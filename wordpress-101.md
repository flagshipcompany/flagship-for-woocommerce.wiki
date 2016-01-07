## [HTTP API](https://codex.wordpress.org/HTTP_API) (request to remote URLs) ##
example

    $url = 'http://httpbin.org/get?a=b&c=d';
    $args = array(
        'headers' => array( "Content-type" => "application/json" )
    );
    $response = wp_remote_get( $url, $args );
    $body = wp_remote_retrieve_body( $response );

helper methods:
* [wp_remote_get](https://codex.wordpress.org/Function_Reference/wp_remote_get)() - Retrieves a URL using the GET HTTP method.
* [wp_remote_post](https://codex.wordpress.org/Function_Reference/wp_remote_post)() - Retrieves a URL using the POST HTTP method.
* [wp_remote_head](https://codex.wordpress.org/Function_Reference/wp_remote_head)() - Retrieves a URL using the HEAD HTTP method.
* [wp_remote_request](https://codex.wordpress.org/Function_Reference/wp_remote_request)() - Retrieves a URL using either the default GET or a custom HTTP method (should be caps) that you specify.