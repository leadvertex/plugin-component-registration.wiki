# LeadVertex handshake plugin component
`Leadvertex\Plugin\Components\Handshake\Registration` - component that is designed for easy
registration of the plugin on LeadVertex. It uses [lcobucci\jwt]("https://github.com/lcobucci/jwt/tree/3.3" "lcobucci\jwt") component.

## Installation
```shell script
composer require leadvertex/plugin-component-handshake
```

## Usage
Registration of the plugin starts with sending a registration uri for your plugin to LeadVertex.
The request containing a `JWT` token would be sent to that uri.

## Example
First of all, you need to configure some environment variables:
```php
$_ENV['LV_PLUGIN_COMPONENT_HANDSHAKE_SCHEME'] = 'https'; // Plugin MUST have a https URI
$_ENV['LV_PLUGIN_COMPONENT_HANDSHAKE_HOSTNAME'] = 'leadvertex.com'; // Hostname MUST be leadvertex.com
$_ENV['LV_PLUGIN_SELF_URI'] = 'https://your.plugin.com/LeadVertexPlugin'; // URI to your plugin
```

You need to receive `JWT` token in LeadVertex request, which would be sent to your URI in `X-PLUGIN-AUTH` header.
```php
// Get JWT as json
/** @var \GuzzleHttp\Psr7\Response  $response */
$jwt = $response->getHeader('X-PLUGIN-AUTH');
```

Then you need to parse `JWT` token like this:
```php
use Lcobucci\JWT\Parser;

$token = (new Parser())->parse($jwt); // Parses from a string
```

With this token you can create a `Registration` model, which validates token info and register it:
```php
$this->registration = new Registration($token);
```

This class instance check this `JWT` fields:
- `iss` MUST be a subdomain of leadvertex.com
- `aud` MUST be your plugin URI

Further requests will be encrypted and you need to decrypt it with signed token. To get it you need to use `getSignedToken()` method:
```php
$signedToken = $this->registration->getSignedToken($jwt);
```

To get raw unencrypted token value you need to use `getLVT()` method:
```php
$rawToken = $this->registration->getLVT();
```

Now you can start to work with you newly registered plugin and receive requests with `$signedToken`.