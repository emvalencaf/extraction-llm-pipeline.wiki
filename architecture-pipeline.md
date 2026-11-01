# Overview

`POST /jobs` returns a presigned upload URL; the PDF lands in S3, an event goes to
SQS, and a Lambda worker runs the graph (load input, anonymize, extract,
validate, repair, restore, finalize) and writes the job to DynamoDB.

Key decisions: [hexagonal layout](decisions-0001-hexagonal-package-and-container-images),
[text-first input](decisions-0002-text-first-input-in-s3-zones),
[anonymization](decisions-0003-reversible-anonymization-with-presidio),
[presigned upload](decisions-0005-presigned-upload-and-s3-events-straight-to-sqs),
[regression gate](decisions-0008-deterministic-regression-gate-with-committed-baseline).
