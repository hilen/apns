# apns

The apns library signs and caches provider tokens with
`jwt` and sends notifications using an HTTP/2-capable `curl`. Its `send`
method returns true when Apple rejects the device token as unusable.
