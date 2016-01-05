# Tracking Performances

It's not possible to be certain about performance start and end times unless present for the whole event.

To account for this uncertainty, a more simplistic approach is to log events e.g. a start, middle or end of a performance, that no busker is present, or perhaps that a busker is setting up.

Performance duration could later be approximated by examining the log.

## Proposed class

### Event
* occurred_at: datetime
* busker: busker_id
* status: integer (enum)
* amplified: boolean
* emotion: enum
* comment: integer (enum)

## Enumerated types
### status
* is_present, setting_up, start, in_progress, end

### emotion
*  happy, sad, angry