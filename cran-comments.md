## Resubmission

This is a maintenance release addressing CRAN's request regarding unavailable Internet resources.

* Updated the package vignette so that examples requiring access to the Chicago Open Data API are not evaluated during non-interactive checks. This prevents temporary API or network unavailability from causing check failures.
* Corrected the no-Internet error message to reference the Chicago Open Data API endpoint.

## R CMD check results

0 errors | 0 warnings | 0 notes
