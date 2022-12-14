# User Management
`Required Permissions: users_permissions_edit`

The User management page allows you to control what permissions each user has and set up permission templates.

![image](https://user-images.githubusercontent.com/120603044/207729637-9662b02f-adc8-4f2b-9478-d1a05e6d1a40.png)

## Users
Users can have one or more roles assigned to them which controls which permission template is used when the first login.

Roles are assigned on the Azure portal: [Assign User Roles](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ManagedAppMenuBlade/Users/objectId/2f005518-f1e1-46ed-a1a1-a2c5634f7bc7/appId/a6004a9a-f6d6-4fd1-ad0e-d269507de480)


To edit a user's permissions, select the user, or multiple users, and tick/untick the checkboxes in the Permissions section.

If not all of the selected users has a permission it will show as an indeterminate checkbox: ![image](https://user-images.githubusercontent.com/120603044/207729685-29724093-e065-49e5-8fea-ad7a0ba3c518.png)

## Templates
Templates can be created by converting a user's permissions into a Template.

Update the permissions for a user, then click "Save as Template" to save the permissions as a new template.

Once the template is created, you can then edit its permissions by selecting it in the template list.

To apply a template to a user, select the user/s the select the template from the dropdown list next to "Load from template".
- Note: Updating a template does not update a user's permissions. You will need to reapply the template to the user after updating the template.

## Permissions
Permissions are grouped into Pages, then general action permissions.

You can click any of the group headers to collapse and expand the groups.