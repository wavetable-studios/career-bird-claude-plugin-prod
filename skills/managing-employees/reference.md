# Employee tool fields

## Contents

- List and fetch
- Create and update
- Invitations
- Reports

## List and fetch

`career-bird:filterEmployees`

- `departmentId`: department. Includes nested departments.
- `roleId`: the employee's role.
- `jobFamilyId`, `levelId`, `managerId`, `status`, `nameSearch`
- `directReportsOnly`: with `managerId`, only direct reports
- `pageNumber` starts at 1. `perPage` max 50.

`career-bird:getEmployeesByIds` takes `ids`. Response `roleId` is the role.

## Create and update

`career-bird:createEmployees` takes `employees[]`: `firstName`, `lastName`, `email`, `title`, `roleId`, optional `departmentId` and `managerId`, `isAdmin` (true grants organization admin access), `sendInvitation` (true emails an invitation).

`career-bird:updateEmployee` updates one person. Omit fields that should stay the same. `roleId: null` clears the role.

`career-bird:setEmployeeDepartment` takes `employeeId` and `departmentId`.

`career-bird:deactivateEmployees` takes `employeeIds`. Organization admin only.

## Invitations

`career-bird:sendEmployeeInvitations` takes `employeeIds` whose status is not invited.

`career-bird:resendEmployeeInvitations` takes `employeeIds` whose status is invited. Sends another email. Does not change status.

## Reports

`career-bird:getDirectReports` and `career-bird:getAllReports` take `managerProfileIds`. A manager can read their own tree. An organization admin can read other managers in the organization. Inactive people are omitted.
