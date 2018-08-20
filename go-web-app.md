# Things to be checked while developing web app

- always follow MVC scheme.(OR NOT?)

- using log, err

- sessions
  – on the browser : check how the session id is transmitted, if it’s in the cookies check that the cookie transmission is ok with your browser. Maybe the browser doesn’t allow cookies in its settings for example. Also, be careful to not have http links on a https website with secure cookies. This was my bug. It seems a classic now, but it was not that easy to detect. Because the cookies were secure, the browser never transmitted the cookie over the http connection, because it only allowed cookie transmission over https, hence session reset. I advise you to look out for : https, secure cookies and redirects, those will be good pointers to the cause of your bug.

– on the network : check that you don’t have any CDNs or other proxy that trim your cookies on the way.

– on the server : the server doesn’t read or write session ids correctly.