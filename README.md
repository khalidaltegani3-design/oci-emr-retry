# oci-emr-retry

A scheduled GitHub Actions job that tries to launch an Oracle Cloud Always Free A1 instance from a preserved boot volume until capacity becomes available.

When the launch succeeds, it opens an issue with the instance's public IP and disables itself.

All credentials and resource IDs are stored in repository secrets.
