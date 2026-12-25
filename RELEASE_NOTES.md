# Employee Profile Extension - Odoo 20

Module: `bhs_hr_personal_information`
Version: `20.0.1.0.3`

## Changes

Move identification_id to hr.version with migration; restrict ID issue fields to HR.

20.0.1.0.3: fix the shifted labels in Preferences > Private and in the Personal tab of the employee form. The permanent address stays hidden and its data is kept.

## Verification

20.0.1.0.3: forty-one tests passed on CE/EE; both screens checked in a browser at three widths.

Previous release: Twenty-nine focused tests and owner/HR/plain/portal role checks passed on CE/EE. Complete Free suite: 203 tests per CE/EE edition; zero test failures or errors.

## Limits

Real v19 employee database upgrade unverified.
