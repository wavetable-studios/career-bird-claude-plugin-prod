# Employee tool fields

## Contents

- List and fetch
- Create and update
- Invitations
- Reports
- Access and titles
- Imports and exports

## List and fetch

`career-bird:filterEmployees`

- `departmentId`: department. Includes nested departments.
- `roleId`: the employee's role.
- `jobFamilyId`, `levelId`, `managerId`, `status`, `nameSearch`
- `isOrganizationAdmin`: true lists organization admins
- `directReportsOnly`: with `managerId`, only direct reports
- `pageNumber` starts at 1. `perPage` max 50.

`career-bird:getEmployeesByIds` takes `ids`. Response `roleId` is the role.

## Create and update

`career-bird:createEmployees` takes `employees[]`: `firstName`, `lastName`, `email`, `title`, `roleId`, optional `departmentId` and `managerId`, `isAdmin` (true grants organization admin access), `sendInvitation` (true emails an invitation).

`career-bird:updateEmployee` updates one person. Omit fields that should stay the same. `roleId: null` clears the role. `departmentIds` replaces every department, and an empty list removes them all.

`career-bird:setEmployeeDepartment` takes `employeeId` and `departmentId`.

`career-bird:deactivateEmployees` takes `employeeIds`. Organization admin only.

## Invitations

`career-bird:sendEmployeeInvitations` takes `employeeIds` whose status is not invited.

`career-bird:resendEmployeeInvitations` takes `employeeIds` whose status is invited. Sends another email. Does not change status.

## Reports

`career-bird:getDirectReports` and `career-bird:getAllReports` take `managerProfileIds`. A manager can read their own tree. An organization admin can read other managers in the organization. Inactive people are omitted.

## Access and titles

`career-bird:setEmployeeAdminAccess` takes `employeeId` and `isOrganizationAdmin`, `isBillingAdmin`, or both.

`career-bird:reactivateEmployees` takes `employeeIds`.

`career-bird:inviteAllUninvitedEmployees` takes `group`: `managers` (people with direct reports) or `employees` (everyone else).

`career-bird:listEmployeesByTitle` takes `titles`. `career-bird:assignRoleByTitle` takes `titles` and `roleId`.

## Imports and exports

`career-bird:startDataImport` takes `connectionId` or `rows[]` (up to 5,000). Each row needs `title`. Optional `employeeId`, `managerEmployeeId`, `email`, `firstName`, `lastName`, `department`, `parentDepartment`, `jobFamily`, and `level`. A row with `employeeId` also needs `firstName`, `lastName`, and `email`. A row without one adds a role, not a person.

`career-bird:getDataImport` takes `importId` and optional `list` (`departments`, `jobFamilies`, `levels`, `roles`, `employees`), `pageNumber`, and `perPage`. Without `list` it returns `waitingRecords[]`. With `list` it returns `outcomes[]`.

`career-bird:submitDataImportDecisions` takes `importId`, `step`, and `decisions[]` of `importedId`, optional `existingId`, and optional `newName`.

`career-bird:cancelDataImport` takes `importId`.

`career-bird:setNightlyImport` takes `connectionId`, `mode` (`off`, `manual`, `exactName`, `ai`), and `notifyEmployeeIds`, which is required unless the mode is `off`.

`career-bird:exportEmployeesCsv` takes optional `departmentId`, `roleId`, `jobFamilyId`, `levelId`, `managerId`, `status`, and `nameSearch`.
