# UC-024: Record an assembly or meeting

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor Participant("A-003: Signed-in user acting as team squad-manager or meeting participant")
actor Admin("A-001: Association administrator")
actor AreaManager("A-008: Sports-area coordinator")
actor GroupCoordinator("A-012: Extra-team group coordinator")
systemBoundary app["Atletico Hub"]
  RecordMeeting("UC-024: Record an assembly or meeting")
  CreateMeetingEntry("Create a meeting calendar entry (squad-manager for team scope)")
  ManageMeetingRecords("Edit the agenda, participant list, or minutes")
end
Participant -- CreateMeetingEntry
Admin -- CreateMeetingEntry
AreaManager -- CreateMeetingEntry
GroupCoordinator -- CreateMeetingEntry
Participant -- ManageMeetingRecords
CreateMeetingEntry --|> RecordMeeting
ManageMeetingRecords ..> : extend RecordMeeting
```

## Goal

Schedule and retain the basic records of an informal association assembly or meeting.

## Actors

- A-003: Signed-in application user participating in the meeting or acting as its team `squad-manager`
- A-001: Association administrator creating a calendar entry for an association-wide meeting
- A-008: Sports-area coordinator acting as area manager for an area meeting
- A-012: Extra-team group coordinator for a group meeting

## Main flow

1. The responsible scope manager creates a calendar entry for the assembly or meeting, as described in [UC-013: Create a non-match activity](UC-013-create-calendar-activity.md).
2. Any meeting participant can create or edit the agenda and participant list.
3. After the meeting, any participant can create or edit its minutes.

## Constraints

- Assemblies and meetings remain informal processes.
- The product records the meeting information without formalizing the process.
- Meeting participants can create and edit the agenda, participant list, and minutes; no separate application permission profile is required for these records.
- The application automatically notifies all meeting participants when a meeting is created or cancelled; its date, time, location, agenda, or participant list changes; or minutes are added or updated.

