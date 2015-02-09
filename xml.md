# XML

Copies of fully serialized XML instance documents for each merged identity shall be kept up-to-date in an Amazon S3 bucket.  Once a file is uploaded to S3; an event will be fired through Amazon Simple Notification Service, which will trigger down stream processing; such as indexing with XTF.

## Schema

[SNAC modified schema in RNG](http://socialarchive.iath.virginia.edu/shared/cpf.rng)