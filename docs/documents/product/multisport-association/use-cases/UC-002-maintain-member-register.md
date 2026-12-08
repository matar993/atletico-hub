# UC-002: Maintain the member register

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor Admin("A-001: Association administrator")
actor SquadManager("A-003: Signed-in application user")
actor AreaManager("A-008: Sports-area manager")
systemBoundary app["Atletico Hub"]
  MaintainRegister("UC-002: Maintain the member register")
  FindEntry("Find an existing member-register entry by codice fiscale")
  CreateEntry("Create a member-register entry if none exists")
  UpdateAnagraphicalData("Update Person data and retain its history")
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

Maintain a person's optional member-register entry, independently from membership cards, team and area participation, and application accounts.

## Actors

- A-001: Association administrator
- A-003: Signed-in application user with the `squad-manager` profile
- A-008: Sports-area manager

## Main flow

1. An association administrator, sports-area manager, or user with the `squad-manager` profile identifies a person to add to the applicable scope and checks for a member-register entry using the person's codice fiscale.
2. If an entry exists and references the intended Person, the authorized user reuses it. If no entry exists, the user finds and selects the existing Person in People or requests creation of a Person there.
3. People creates any missing Person and returns its stable identity. Membership creates a member-register entry linked to that identity and records the codice fiscale.
4. When a membership card is later paid and issued, the association administrator links it to the existing entry through [UC-001: Issue a seasonal membership card](UC-001-issue-seasonal-membership-card.md).
5. When a person reports a change to their anagraphical data, the association administrator updates the Person record in People; People retains the change history.
6. Cards issued in later sports seasons are linked to the same member-register entry.
7. Team participation, area participation, membership status, and application-account access remain distinct. Every application account identifies a Person, but a Person does not need a member-register entry.

## Resolve a Person identity conflict

- If a codice fiscale finds a member-register entry linked to a different Person than the one selected, the system blocks creation or linking until the identity is verified.
- The association administrator checks whether the wrong Person was selected or whether duplicate Person identities exist.
- For a verified duplicate, the association administrator requests a manual merge in People and coordinates conflict resolution with the owning contexts before the merge.
- The merge is blocked until Identity resolves a conflict where both Persons have an account, Membership resolves a conflict where both have a member-register entry, Sports organization resolves duplicate roster entries for the same team and sports season and duplicate federation registrations for the same federation and sports season, and Activities and participation resolves duplicate attendance or call-up entries for the same activity or match. Duplicates are never collapsed automatically.
- Once the conflicts are resolved, People keeps one canonical PersonId and publishes `PersonMerged(canonicalPersonId, mergedPersonIds)`.
- Identity, Membership, Sports organization, Finance, and Activities and participation apply the event, redirect their references to the canonical PersonId, preserve their histories, and confirm completion to People. People marks the merge complete after every context confirms. The system never matches or merges Persons automatically.

## Constraints

- A person's membership may change from one sports season to another.
- A Person can have at most one member-register entry.
- A Person may have an application account without having a member-register entry.
- A codice fiscale is required for a member-register entry and prevents duplicate entries; a Person without a member-register entry does not need one.
- Member-register entries reference the stable Person identity. The codice fiscale identifies entries in the register, not Persons across the whole system.
- People owns current anagraphical data and its change history. Membership owns the codice fiscale, member-register status, cards, and membership and season history.
- People creates a Person during this use case when no suitable Person identity exists; the member-register entry is then linked by PersonId.
- An entry may exist before the person has a membership card.
- Association administrators can create entries at association scope; sports-area managers can create entries for their area; users with the `squad-manager` profile can create entries for their team.
- Existing player records alone do not establish that a person has a current membership card.
- A minor cannot hold a membership card.
- For a Person with a member-register entry, the entry has a status that indicates whether a system account exists for that person.
- A person without a current-season card may still have an application account and participate in a team or sports area. A season change or lack of a new card alone does not mean the person has left the association.
- When a person leaves the association, the member-register entry remains, its status changes to indicate that no system account exists, and the application account is deleted.
- Member-register entries, status, card history, and membership history are retained indefinitely; deleting the application account does not delete them.
