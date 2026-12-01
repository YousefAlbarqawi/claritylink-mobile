# ClarityLink Mobile

React Native app for ClarityLink, a marketplace where clients post software projects, an LLM drafts the first requirements, an engineer writes the SRS, and developers bid on the work. The backend is in [claritylink-api](https://github.com/YousefAlbarqawi/claritylink-api).

Built in 2024 with Expo.

## Stack

- Expo and React Native
- React Navigation (stack and drawer)
- React Native Elements and React Native Paper for UI
- Axios for API calls
- expo-document-picker, expo-file-system and expo-sharing for uploading and opening SRS PDFs

## Screens

| Screen | Who uses it | What it does |
|---|---|---|
| `SignIn`, `Login` | everyone | register as a client, developer or engineer, then log in |
| `Dashboard` | everyone | entry point, changes by account type |
| `AddProject`, `ProjectQuestions` | client | create a project and answer the four setup questions |
| `AiChat` | client | see the requirements draft the LLM wrote from the answers |
| `RecieveInput`, `RecieveSrs` | engineer | read the client's input, upload the finished SRS |
| `Projects`, `ProjectDetails` | developer, engineer | browse open projects |
| `PlaceBid`, `AcceptBids` | developer, client | place a bid, or review and accept one |
| `SelectChats`, `ChatRoom` | client, developer | message the person on the accepted bid |

The API keeps the logged in user and current project in a server session, so most requests don't send a user id at all.

## Running locally

```bash
npm install
npx expo start
```

The API address is hardcoded as a LAN IP in the screens. Change it to your machine's IP before running.

## What i would change today

- Move the API base URL into one config file instead of repeating it in every screen.
- Add a shared Axios instance with error handling, the same way the web projects do.
