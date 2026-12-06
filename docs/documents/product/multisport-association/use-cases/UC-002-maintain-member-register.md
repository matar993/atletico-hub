# UC-002: Maintain the member register

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor Admin("A-001: Association administrator")
actor SquadManager("A-003: Signed-in application user")
actor AreaManager("A-008: Sports-area coordinator")
systemBoundary app["Atletico Hub"]
  MaintainRegister("UC-002: Maintain the member register")
  FindEntry("Find an existing person by codice fiscale")
  CreateEntry("Create a member-register entry if none exists")
  UpdateAnagraphicalData("Update anagraphical data and retain its history")
end
Admin -- MaintainRegister
SquadManager -- MaintainRegister
AreaManager -- MaintainRegister
Admin -- CreateEntry
SquadManager -- CreateEntry
AreaManager -- CreateEntry
Admin -- UpdateAnagraphicalData
MaintainRegister ..> : include FindEntry
CreateEntry ..> : extend MaintainRegister
UpdateAnagraphicalData ..> : extend MaintainRegister
```

## Goal

Maintain person records independently from membership cards, team and area participation, and application accounts.

## Actors

- A-001: Association administrator
- A-003: Signed-in application user with the `squad-manager` profile
- A-008: Sports-area manager

## Main flow

1. An association administrator, sports-area manager, or user with the `squad-manager` profile identifies a person to add to the applicable scope.
2. The authorized user uses the person's codice fiscale to check for an existing member-register entry.
3. If no entry exists, the authorized user creates one without requiring a membership card; if an entry exists, they reuse it.
4. When a membership card is later paid and issued, the association administrator links it to the existing entry through [UC-001: Issue a seasonal membership card](UC-001-issue-seasonal-membership-card.md).
5. When a person reports a change to their anagraphical data, the association administrator updates the existing entry and retains its history.
6. Cards issued in later sports seasons are linked to the same entry.
7. Team participation, area participation, membership status, and application-account access remain distinct.

## Constraints

- A person's membership may change from one sports season to another.
- Each person has a single member-register entry.
- The codice fiscale is used to identify a person and prevent duplicate member-register entries.
- An entry may exist before the person has a membership card.
- Association administrators can create entries at association scope; sports-area managers can create entries for their area; users with the `squad-manager` profile can create entries for their team.
- Existing player records alone do not establish that a person has a current membership card.
- A minor cannot hold a membership card.
- The member-register entry has a status that indicates whether a system account exists for that person.
- A person without a current-season card may still have an application account and participate in a team or sports area. A season change or lack of a new card alone does not mean the person has left the association.
- When a person leaves the association, the member-register entry remains, its status changes to indicate that no system account exists, and the application account is deleted.
- The member-register entry and its status and update history are retained indefinitely; deleting the application account does not delete them.
