# agile-wroking-backend

This project is the backend for the *real world* mini-program *AgileWorking*. *AgileWorking* is a mini-program used for internal department meeting room and team management. The frontend implementation of the mini-program can be found at this project: [agile-working](https://github.com/wufajin/agile-working-1.0.0).

## Features

- Fully utilizes *Java8* functional coding style for concise, efficient, and readable code.
- Organizes code using a [Domain-driven design](https://en.wikipedia.org/wiki/Domain-driven_design) style to handle complex logic.
- Built with *SpringBoot*, following *Convention Over Configuration* for zero-configuration setup.
- Provides *Restful* style APIs for easy frontend access.
- Supports session management and security control for mini-program interface calls.
- Supports meeting reminders and inviting others to join meetings.

## Demo

![](docs/demo.gif)

## Build

### Prerequisites

- Jdk1.8+
- Installed and configured [Maven](http://maven.apache.org/install.html)
- Installed [Git](https://git-scm.com/downloads)

### Build Steps

- git clone https://github.com/7upcat/agile-wroking-backend.git
- cd agile-working-backend
- mvn package
- java -jar target\agile-working-backend-1.0.3.jar

## Unit Testing

- Before running unit tests, set the profile `spring.profiles.active=dev` in *src/main/resources/application.properties*. This will automatically connect to the test database and recreate tables before each case is executed.
- Run unit tests: `mvn test`

## API List

The interface design follows the *Restful* **API** style. Services under the **Public** label can be accessed directly; services under the **Private** label must specify `Authorization` (Token) and `Subject` (WeChat openId) in the HTTP header:

- 【Public】Obtain user `openId` via `jsCode`: `/agileworking/wechat/openid/{jsCode}`. Upon success, the openId is returned in the payload.

- 【Public】Query team list, returns all teams: `/agileworking/teams`

- 【Public】Check if a user with a specific `openId` has joined a specific team: **GET** `/agileworking/team/{teamId}/user/{openId}`. If joined, it returns `User` information and a `token`.

- 【Public】Join a specified team: **POST** `/agileworking/team/{id}/join`. Upon success, it returns `User` and `token`.

  + name
  + mobileNo
  + openId/WeChat openId
  + nickName/WeChat nickname
  + avatarUrl/WeChat avatar url
  + token/Team join password

- 【Public】Query a specific schedule by `id`: **GET** `/agileworking/schedules/{id}`, including schedule participants. This interface is currently public for inviting other users to open the mini-program; it will be changed back to private after frontend optimization.

- 【Private】Query all meeting room lists under a specific team: **GET** `/agileworking/meetingRooms/{teamId}`

- 【Private】Create/Modify schedule: **POST** `/agileworking/meetingRooms/{id}/schedule?formId=?`
  + id/Schedule id (optional, empty for creation)
  + title
  + date/Date in `yyyy-MM-dd` format
  + startTime (hh:min)
  + endTime (hh:min)
  + creatorOpenId/Creator's WeChat openId
  + creatorNickName/Creator's WeChat nickname
  + creatorAvatarUrl/Creator's WeChat avatar URL
  + repeatMode/Meeting repeat mode (N-No repeat/W-Weekly)

- 【Private】Cancel schedule: **DELETE** `/agileworking/meetingRooms/schedule/{id}`

- 【Private】Query schedules for a specific meeting room on a specific date: **GET** `/agileworking/meetingRooms/{id}/schedule?date=yyyyMMdd`

- 【Private】Accept meeting invitation: **POST** `/agileworking/schedules/{id}/join`

  + openId/Invitee's WeChat openId
  + nickName/Invitee's WeChat nickname
  + avatarUrl/Invitee's WeChat avatar URL
  + formId/Form id, used for subsequent WeChat message notifications

- 【Private】Query joined meetings: **GET** `/agileworking/participant/{openId}?date=yyyyMMdd`

  + scheduleId
  + meetingRoomId
  + date/Schedule date
  + title/Meeting subject
  + openId/Participant's WeChat openId
  + roomNo/Meeting room
  + startTime
  + endTime
  + repeatMode/Meeting repeat mode (N-No repeat/W-Weekly)
