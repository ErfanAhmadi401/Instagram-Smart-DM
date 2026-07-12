# Instagram Smart DM 

Smart Instagram direct message automation triggered by post comments.

## Features 

- Send automatic direct messages when users comment on Instagram posts. 
- Support two reply modes for each post: 
- Reply to all comments. - Reply only to comments containing predefined keywords. 
- Ignore comment replies and process only top-level comments. 
- Allow repeated comments from the same user to be processed individually. 
- Built with FastAPI and Instagram Graph API.

## Planned Workflow 

1. Receive comment events from Instagram Webhooks. 
2. Check the configured reply mode for the related post. 
3. Validate keywords if keyword mode is enabled. 
4. Send a direct message through Instagram Messaging API. 
5. Log events and responses for monitoring and debugging. 

## Technologies 

- Python 3 
- FastAPI 
- Uvicorn 
- Instagram Graph API
- SQLite / PostgreSQL (planned)

## Status 

This project is currently in the initial setup phase.
