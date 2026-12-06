# Vessel Alert and Subscription Architecture Plan
2026-12-04


## Overview

The system will move away from separate `apub` and `vpub` message models and instead use a single unified **Alerts** collection representing all vessel-related events.

The guiding principle is:

> A river event occurs, an alert record is created, and multiple consumers may act on that alert.

Consumers may include:

- Web clients
- SMS notifications
- Email notifications
- RSS feeds
- Future Telegram channels
- Future integrations

All distribution methods use the same alert record as the source of truth.

---

# Control Data

Replace separate event counters with a single alert sequence.

Current:

```json
{
    "_id": "mmsiControlData",
    "liveVesselID": "ControlData",
    "lastAlertID": 118362,
    "lastVoiceID": 17925
}
```

Proposed:

```json
{
    "_id": "mmsiControlData",
    "liveVesselID": "ControlData",
    "lastAlertID": 136287
}
```

Every alert increments `lastAlertID` regardless of alert type.

Clients determine relevance by examining alert metadata.

---

# Alerts Collection

Collection Name:

```text
alerts
```

Model Name:

```javascript
AlertsModel
```

REST:

```text
/alerts/:alertID
/alerts/any
/alerts/passenger
/alerts/watched
/alerts/latest
```

---

# Alert Types

Two initial alert categories:

```text
waypoint
marker
```

### waypoint

Major navigation landmarks:

```text
Bridges
Dams
Locks
```

### marker

River mile marker announcements.

---

# Vessel Types

Values:

```text
any
passenger
watched
```

---

# Alert Event Codes

Examples:

```text
deltaua
m517dp
```

Store both the compact event code and decomposed fields.

Example:

```javascript
{
    alertEvent: "m517dp",
    alertType: "marker",
    alertDir: "d",
    alertVesselType: "passenger"
}
```

---

# Alerts Schema

```javascript
const AlertSchema = new mongoose.Schema({

    _id: {
        type: Number,
        required: true
    },

    alertID: {
        type: Number,
        required: true
    },

    alertTS: {
        type: Number,
        required: true
    },

    alertDate: {
        type: String,
        required: true
    },

    alertText: {
        type: String,
        required: true
    },

    alertType: {
        type: String,
        required: true
    },

    alertEvent: {
        type: String,
        required: true
    },

    alertVesselType: {
        type: String,
        required: true
    },

    alertVesselID: {
        type: String,
        required: true
    },

    alertVesselName: {
        type: String
    },

    alertVesselImageUrl: {
        type: String
    },

    alertRangeMile: {
        type: Number
    },

    alertDir: {
        type: String
    },

    alertVoiceUrl: {
        type: String
    }

}, {
    strict: false
});
```

---

# Subscription Collection

Collection:

```text
subscriptions
```

Model:

```javascript
SubscriptionsModel
```

---

# Example Subscription Schema

```javascript
const SubscriptionSchema = new mongoose.Schema({

    subscriptionID: {
        type: Number,
        required: true
    },

    userID: {
        type: String,
        required: true
    },

    enabled: {
        type: Boolean,
        default: true
    },

    vesselIDs: {
        type: [String],
        default: []
    },

    vesselTypes: {
        type: [String],
        default: []
    },

    alertTypes: {
        type: [String],
        default: []
    },

    alertEvents: {
        type: [String],
        default: []
    },

    directions: {
        type: [String],
        default: []
    },

    rangeCenter: {
        type: Number
    },

    rangeUpstream: {
        type: Number,
        default: 0
    },

    rangeDownstream: {
        type: Number,
        default: 0
    },

    smsEnabled: {
        type: Boolean,
        default: false
    },

    smsNumber: {
        type: String
    },

    emailEnabled: {
        type: Boolean,
        default: false
    },

    emailAddress: {
        type: String
    }

});
```

---

# Event Processing Workflow

```text
AIS Position Update
        ↓
Waypoint/Marker Detection
        ↓
Create Alert Record
        ↓
Save Alert
        ↓
Update lastAlertID
        ↓
Filter Alert Against Subscriptions
        ↓
Generate Notifications
```

---

# Subscription Matching Logic

A subscription matches when all enabled filters are satisfied.

Example alert:

```javascript
{
    alertType: "marker",
    alertEvent: "m517dp",
    alertRangeMile: 517,
    alertDir: "d",
    alertVesselID: "367123456",
    alertVesselType: "passenger"
}
```

Range matching:

```javascript
minimum = rangeCenter - rangeDistance;
maximum = rangeCenter + rangeDistance;
```

Example:

```text
520 ± 20 miles
=> 500 through 540
```

The alert matches when:

```javascript
alertRangeMile >= minimum &&
alertRangeMile <= maximum
```

---

# Individual Vessel Monitoring

Example:

```javascript
{
    vesselIDs: ["367123456"],
    alertTypes: ["waypoint"]
}
```

Meaning:

> Notify me whenever Quality of Life passes a major waypoint.

---

# Final Architecture

```text
AIS
 ↓
Position Processing
 ↓
Event Detection
 ↓
Create Alert
 ↓
Store Alert
 ↓
Update lastAlertID
 ↓
Find Matching Subscriptions
 ↓
Generate Notifications

 ├─ SMS
 ├─ Email
 ├─ RSS
 ├─ Web Clients
 └─ Future Telegram
```

The Alerts collection becomes the single authoritative event stream, while all notification and client systems consume and filter the same standardized data.
