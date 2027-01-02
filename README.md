# apns

The apns library signs and caches provider tokens with
`jwt` and sends notifications through the system networking service. Its `send`
method returns true when Apple rejects the device token as unusable.
