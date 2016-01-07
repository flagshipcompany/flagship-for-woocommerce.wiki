## [HTTP API](https://codex.wordpress.org/HTTP_API) (request to remote URLs) ##
example

    $url = 'http://httpbin.org/get?a=b&c=d';
    $args = array(
        'headers' => array( "Content-type" => "application/json" )
    );
    $response = wp_remote_get( $url, $args );
    $body = wp_remote_retrieve_body( $response );