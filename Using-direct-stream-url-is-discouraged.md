# Why

Using the Icecast stream url directly as source property is discouraged.

Icecast.js needs to analyze the url's headers to guess its type to handle it correctly ; to do so, an initial HTTP request to the url must be done by your browser.

This initial request will : 

- Fakely increment your listener count
- Initiate an unecessary streaming routine in the Icecast server (memory / CPU usage)
- Download some unecessary bytes before closing the request (bandwidth).

In addition, a final stream URL only has one quality and one encoding. Your browser may not handle this encoding or need a higher/lower quality, giving a chance to Icecast.js to parse Icecast playlist to choose the best stream is encouraged.