* Purchase domain on route53.
* Create hosted zone from domain.
* Approve and verify domain in github
  * Add TXT record
* Approve and verify domain for pages project production build repo on github
  * Add TXT record


The idea here would be to offer hosting inside a orgs dedicated github account. This would provide the org with more flexibility. The default though will be hosting within rollthecloud w/ access to the custom domain if one is being used. Another options could be shared hosting where multiple sites use the same codebase. Although I'm not so sure how much sense this makes. It seems like the best approach is dedicated sites per org. This will make things easier to manage and put gaurd rails around.