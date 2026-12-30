# BuildSafety

A ServiceNow scoped application defining **AI Devices** and **Device Request** tables. The source includes a device number field, list layouts, roles and access control records.

After import, inspect the device dictionary and compare list visibility between a test user with the application role and one without it.

## Import into ServiceNow

1. Use a development instance with Studio access and permission to import applications.
2. In Studio, select **Import From Source Control** and enter `https://github.com/niranjan185/BuildSafety.git`.
3. Choose the repository’s default branch and an approved Git credential if prompted.
4. Open the imported application and review the table definitions and access controls before adding sample data.

[Source control settings](sn_source_control.properties) identify the application files. The XML records under the application directory belong to the ServiceNow platform.
