# Caliber API
## Training Service
* Data about batches, employees, and associates
* API Documentation https://caliber2-mock.revaturelabs.com/mock/training/swagger-ui.html
* Only API with endpoints in use currently.

## Evaluation Service
* Data about assessments, grades, and mock interview notes
* API Documentation https://caliber2-mock.revaturelabs.com/mock/evaluation/swagger-ui.html
* Three endpoints:
1. Assessments: A "challenge" in the org. Still needs to be retrieved from API.
2. Grades: How trainees did on a challenge
3. notes: General notes about trainees _from admins_

## Category Service
* Data about categories for QC Sessions and Assessments
* API Documentation: https://caliber2-mock.revaturelabs.com/mock/category/swagger-ui.html
* Only 1 endpoint.
* Are these stacks? are these primary/sub techs?
* Needs to be uploaded to the org.

## Quality Audit Service
* Data about QC Results
* API Documentation: https://caliber2-mock.revaturelabs.com/mock/qa/swagger-ui.html
* Two endpoints:
1. qc-category endpoint: Batch to stack and Week
2. Notes: These are evaluations of the batch or an employee _from QC_