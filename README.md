Verify a public clock API response — result

Endpoint used: https://timeapi.io/api/Time/current/zone?timeZone=UTC
HTTP status code: 200
UTC timestamp returned (dateTime field): 2026-12-04T19:04:58.0603972
Time checked: 2026-12-04T19:04:55Z (local UTC just before the call; 2026-12-05 02:04:55 WIB). Local UTC just after the call was 2026-12-04T19:04:57Z, consistent with the returned timestamp.
Time zone in response: UTC (dayOfWeek: Friday, dstActive: false)

Full JSON response:
{"year":2026,"month":12,"day":4,"hour":19,"minute":4,"seconds":58,"milliSeconds":60,"dateTime":"2026-12-04T19:04:58.0603972","date":"12/04/2026","time":"19:04","timeZone":"UTC","dayOfWeek":"Friday","dstActive":false}

Notes: one GET request, about 2.2 seconds. No screenshot was required, so none is attached. A fresh call will be re-run at delivery time so the timestamp is current when the proof is submitted.
