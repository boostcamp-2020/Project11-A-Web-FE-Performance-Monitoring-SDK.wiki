### node의 http 모듈 request에는 무엇이 들어있는가
http.Server의 request, http.ClientRequest의 response로 http.IncomingMessage 동일한 객체가 사용된다.
>An IncomingMessage object is created by http.Server or http.ClientRequest and passed as the first argument to the 'request' and 'response' event respectively. It may be used to access response status, headers and data.

```javascript
class IncomingMessage extends stream.Readable {
        constructor(socket: Socket);

        aborted: boolean;
        httpVersion: string;
        httpVersionMajor: number;
        httpVersionMinor: number;
        complete: boolean;
        /**
         * @deprecate Use `socket` instead.
         */
        connection: Socket;
        socket: Socket;
        headers: IncomingHttpHeaders;
        rawHeaders: string[];
        trailers: NodeJS.Dict<string>;
        rawTrailers: string[];
        setTimeout(msecs: number, callback?: () => void): this;
        /**
         * http.Server에서 얻은 요청에만 유효합니다.(Only valid for request obtained from http.Server.)
         */
        method?: string;
        /**
         * http.Server에서 얻은 요청에만 유효합니다.(Only valid for request obtained from http.Server.)
         */
        url?: string;
        /**
         * http.ClientRequest에서 얻은 응답에만 유효합니다.(Only valid for response obtained from http.ClientRequest.)
         */
        statusCode?: number;
        /**
         * http.ClientRequest에서 얻은 응답에만 유효합니다.(Only valid for response obtained from http.ClientRequest.)
         */
        statusMessage?: string;
        destroy(error?: Error): void;
    }
```

### express의 Request에는 무엇이 들어있는가
기본적으로 http모듈의 IncomingMessage를 확장시킨 객체를 사용한다

```javascript
export interface Request<P = ParamsDictionary, ResBody = any, ReqBody = any, ReqQuery = ParsedQs> extends http.IncomingMessage, Express.Request {
  /**
   * Transport Layer Security(TLS)로 요청했을 경우
   * "http" 나 "https" 프로토콜을 문자열로 반환합니다.
   * "trust proxy" 설정이 활성화되면 "X-Forwarded-Proto"
   * 헤더 필드가 신뢰됩니다. https를 제공하는 역방향 프록시 뒤에서 실행중인 경우 이 기능을 사용할 수 있습니다.
   */
  protocol: string;
  /**
   * 다음의 축약:
   *
   *    req.protocol == 'https'
   */
  secure: boolean;
  /**
   * 원격 주소를 반환합니다. 
   * "trust proxy" 가 'true'인 경우
   * upstream 주소를 반환합니다.
   */
  ip: string;
  /**
   * "trust proxy" 가 'true'인 경우
   * "X-Forwarded-For"의 ip주소 리스트를 parse 합니다.
   *
   * For example if the value were "client, proxy1, proxy2"
   * you would receive the array `["client", "proxy1", "proxy2"]`
   * where "proxy2" is the furthest down-stream.
   */
  ips: string[];
  /**
   * Return subdomains as an array.
   *
   * Subdomains are the dot-separated parts of the host before the main domain of
   * the app. By default, the domain of the app is assumed to be the last two
   * parts of the host. This can be changed by setting "subdomain offset".
   *
   * For example, if the domain is "tobi.ferrets.example.com":
   * If "subdomain offset" is not set, req.subdomains is `["ferrets", "tobi"]`.
   * If "subdomain offset" is 3, req.subdomains is `["tobi"]`.
   */
  subdomains: string[];
  /**
   * 다음의 축약: `url.parse(req.url).pathname`.
   */
  path: string;
  /**
   * Parse the "Host" header field hostname.
  */
  hostname: string;
  /**
   * Check if the request is fresh, aka
   * Last-Modified and/or the ETag
   * still match.
   */
  fresh: boolean;
  /**
   * Check if the request is stale, aka
   * "Last-Modified" and / or the "ETag" for the
   * resource has changed.
   */
  stale: boolean;
  /**
   * Check if the request was an _XMLHttpRequest_.
   */
  xhr: boolean;
  //body: { username: string; password: string; remember: boolean; title: string; };
  body: ReqBody;
  //cookies: { string; remember: boolean; };
  cookies: any;
  method: string;
  params: P;
  query: ReqQuery;
  route: any;
  signedCookies: any;
  originalUrl: string;
  url: string;
  baseUrl: string;
  app: Application;

  res?: Response<ResBody>;
  next?: NextFunction;
}
```

### http 모듈의 Incoming Header에는 어떤 property가 들어오는가
```javascript
interface IncomingHttpHeaders extends NodeJS.Dict<string | string[]> {
        'accept'?: string;
        'accept-language'?: string;
        'accept-patch'?: string;
        'accept-ranges'?: string;
        'access-control-allow-credentials'?: string;
        'access-control-allow-headers'?: string;
        'access-control-allow-methods'?: string;
        'access-control-allow-origin'?: string;
        'access-control-expose-headers'?: string;
        'access-control-max-age'?: string;
        'access-control-request-headers'?: string;
        'access-control-request-method'?: string;
        'age'?: string;
        'allow'?: string;
        'alt-svc'?: string;
        'authorization'?: string;
        'cache-control'?: string;
        'connection'?: string;
        'content-disposition'?: string;
        'content-encoding'?: string;
        'content-language'?: string;
        'content-length'?: string;
        'content-location'?: string;
        'content-range'?: string;
        'content-type'?: string;
        'cookie'?: string;
        'date'?: string;
        'expect'?: string;
        'expires'?: string;
        'forwarded'?: string;
        'from'?: string;
        'host'?: string;
        'if-match'?: string;
        'if-modified-since'?: string;
        'if-none-match'?: string;
        'if-unmodified-since'?: string;
        'last-modified'?: string;
        'location'?: string;
        'origin'?: string;
        'pragma'?: string;
        'proxy-authenticate'?: string;
        'proxy-authorization'?: string;
        'public-key-pins'?: string;
        'range'?: string;
        'referer'?: string;
        'retry-after'?: string;
        'sec-websocket-accept'?: string;
        'sec-websocket-extensions'?: string;
        'sec-websocket-key'?: string;
        'sec-websocket-protocol'?: string;
        'sec-websocket-version'?: string;
        'set-cookie'?: string[];
        'strict-transport-security'?: string;
        'tk'?: string;
        'trailer'?: string;
        'transfer-encoding'?: string;
        'upgrade'?: string;
        'user-agent'?: string;
        'vary'?: string;
        'via'?: string;
        'warning'?: string;
        'www-authenticate'?: string;
    }
```