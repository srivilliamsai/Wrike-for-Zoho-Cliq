# Wrike for Zoho Cliq

A comprehensive Zoho Cliq extension that seamlessly integrates Wrike project management into your team chat workflow. Manage tasks, collaborate on projects, and stay updated on work progress without leaving Cliq.

![Wrike Logo](https://i.postimg.cc/Wzq58K7J/wrikelogo.png)

## Features

### Core Task Management
- **Create Tasks** - Create new tasks in Wrike folders/projects with full details
- **Create Subtasks** - Create subtasks under parent tasks for better organization
- **View Tasks** - Display all tasks within a folder with rich details and interactive cards
- **View Task Details** - See comprehensive task information including assignees, dates, and status
- **Search Tasks** - Search across all tasks in your workspace with keyword filters
- **Update Task Status** - Change task status (Active, Completed, Deferred, Cancelled)
- **Assign Tasks** - Assign or reassign tasks to team members
- **Add Comments** - Collaborate by adding comments to tasks with smart folder selection
- **Complete Tasks** - Mark tasks as complete with one click

### Workspace Organization
- **Create Spaces** - Organize work into top-level spaces
- **Create Folders** - Create folders and projects within spaces
- **Create Projects** - Set up new projects with proper hierarchy
- **View Workspace** - Overview of your entire workspace structure
- **View Team Members** - Browse all contacts in your Wrike account

### Advanced Features
- **Channel Mapping** - Map Cliq channels to Wrike folders for notifications
- **Webhook Integration** - Real-time notifications for task updates, comments, and changes
- **Link Preview** - Rich previews when sharing Wrike task URLs in Cliq
- **Message Actions** - Create tasks directly from chat messages
- **Interactive Widget** - Browse folders, tasks, and team members in a tabbed interface
- **Help Menu** - Paginated help documentation with Switch Account feature

### Notification Events
When you map a channel to a Wrike folder, receive real-time notifications for:
- Task Created
- Task Updated
- Task Completed
- Task Deleted
- Comment Added
- Status Changed
- Assignee Changed
- Date Changed
- Attachment Added

## Command Usage

### Slash Command
Type `/wrike` in any Cliq chat to access the interactive menu:

```
/wrike
```

Available menu options:
1. **Workspace Menu** - Create spaces, folders, and projects; search tasks
2. **Tasks Menu** - Create, view, update, and manage tasks
3. **Team Menu** - View team members and contacts
4. **Notifications Menu** - Map/unmap channels for webhook notifications
5. **Help Menu** - View documentation and switch accounts

### Bot Menu
Click on the Wrike Bot to access the same menu system directly.

### Widget
Access the Wrike Widget for a tabbed interface showing:
- **Folders Tab** - Browse all your folders and projects
- **Tasks Tab** - View tasks across your workspace
- **Team Tab** - See all team members with avatars and roles

### Message Actions
Right-click any message → **More** to access quick actions:
- **Create Task** - Create a Wrike task from the message
- **Add Comment** - Add message as comment to existing task
- **Attach File** - Attach message content as file to task
- **Log Time** - Log time spent on task from message

## Installation Guide

### Prerequisites
1. **Zoho Cliq Account** - Sign up at https://cliq.zoho.com/
2. **Wrike Account** - Active Wrike account with API access
3. **Admin Access** - Admin permissions in Zoho Cliq to install extensions

### Step 1: Set Up Wrike OAuth Connection

1. Go to your Wrike account → **Settings** → **Apps & Integrations** → **API**
2. Click **Create New App**
3. Configure the OAuth 2.0 application:
   - **App Name**: Wrike for Zoho Cliq
   - **Redirect URI**: `https://cliq.zoho.com/oauth2callback` (or get from Zoho Cliq)
   - **Scopes**: Default (recommended) or customize based on needs
4. Save and note your **Client ID** and **Client Secret**

### Step 2: Create Zoho Cliq Extension

1. In Zoho Cliq, go to **Administration** → **Extensions**
2. Click **Create Extension**
3. Choose **Zoho Platform** deployment type
4. Name your extension: "Wrike for Zoho Cliq"
5. Upload all extension files from this repository

### Step 3: Configure Wrike Connection

1. In extension settings, go to **Connections**
2. Create a new OAuth 2.0 connection:
   - **Connection Name**: `wrike` (must be exactly this)
   - **Connection Link Name**: `wrike`
   - **Authorization URL**: `https://www.wrike.com/oauth2/authorize/v4`
   - **Access Token URL**: `https://www.wrike.com/oauth2/token`
   - **Refresh Token URL**: `https://www.wrike.com/oauth2/token`
   - **Scope**: `Default`
   - **Client ID**: (from Step 1)
   - **Client Secret**: (from Step 1)

### Step 4: Set Up Database Tables

Create three database tables in the extension:

#### Table 1: wrikedb
```
Fields:
- userid (Text) - Primary key
- accountid (Text)
- accountname (Text)
```

#### Table 2: wrikezapikey
```
Fields:
- userid (Text) - Primary key
- zapikey (Text)
```

#### Table 3: wrikechannelmapping
```
Fields:
- id (Auto-generated)
- userid (Text)
- channelid (Text)
- channelname (Text)
- metadata (JSON) - Stores folder ID and webhook ID
```

### Step 5: Upload Extension Files

Upload all files maintaining the directory structure:

```
Extension Root/
├── Bots/
│   └── Wrike_Bot/
│       ├── Welcome_Handler.dg
│       └── Menu/
│           ├── Help.dg
│           ├── Notifications.dg
│           ├── Tasks.dg
│           ├── Team.dg
│           └── Workspace.dg
├── Commands/
│   └── wrike/
│       ├── Execution_Handler.dg
│       └── Suggestion_Handler.dg
├── Functions/
│   ├── addcomment/
│   ├── assigntask/
│   ├── completetask/
│   ├── connect/
│   ├── createfolder/
│   ├── createproject/
│   ├── createspace/
│   ├── createsubtask/
│   ├── createtask/
│   ├── mapchannel/
│   ├── mapchannelform/
│   ├── searchtasks/
│   ├── switchaccount/
│   ├── unmapchannel/
│   ├── updatetaskstatus/
│   ├── viewcontent/
│   ├── viewtaskdetails/
│   ├── viewtasks/
│   └── viewworkspace/
├── Extension_Handler/
│   ├── Incoming_Webhook_Handler.dg
│   └── Link_Handler/
│       └── Preview_handler.dg
├── Message_Actions/
│   ├── Add_Comment.dg
│   ├── Attach_File.dg
│   ├── Create_Task.dg
│   └── Log_Time.dg
└── Widgets/
    └── Wrike.dg
```

### Step 6: Publish and Install

1. Test the extension in sandbox mode
2. Publish the extension to your organization
3. Install it to your Zoho Cliq workspace
4. Users can now type `/wrike` to start using it

## Usage Examples

### Creating Your First Task

1. Type `/wrike` in any chat
2. Select **Tasks Menu** → **Create Task**
3. Choose a folder/project from the dropdown
4. Fill in task details:
   - **Title**: Task name (required)
   - **Description**: Detailed description with rich text support
   - **Assignees**: Select team members (multi-select)
   - **Status**: Active, Completed, Deferred, or Cancelled
   - **Priority**: High, Normal, or Low
   - **Due Date**: Select from calendar
5. Click **Create Task**
6. Task is created in Wrike and confirmation appears in Cliq

### Setting Up Channel Notifications

1. Open your desired Cliq channel
2. Type `/wrike`
3. Select **Notifications Menu** → **Map Channel**
4. Generate webhook token when prompted (first time only)
5. Choose the Wrike folder/project to monitor
6. Select notification events to receive (Task Created, Updated, etc.)
7. Click **Map Channel**
8. Real-time notifications will now appear in this channel for selected events

### Viewing Tasks in Widget

1. Click the **Wrike** widget icon in Cliq sidebar
2. Navigate to **Tasks** tab
3. See all your tasks with:
   - Task titles and descriptions
   - Status indicators
   - Assignee avatars
   - Due dates
4. Click any task for quick actions

### Creating Task from Message

1. Find a message you want to convert to a task
2. Right-click the message → **More** → **Create a To-do**
3. Form opens with message content pre-filled
4. Select folder and add any additional details
5. Submit to create task in Wrike

## Project Structure

```
Wrike-for-Zoho-Cliq/
├── .gitignore                          # Git ignore rules
├── README.md                           # This file
│
├── Bots/                               # Bot configuration
│   └── Wrike_Bot/
│       ├── Welcome_Handler.dg          # Bot welcome message
│       └── Menu/                       # Menu handlers (5 menus)
│           ├── Help.dg                 # Help menu with pagination
│           ├── Notifications.dg        # Channel mapping menu
│           ├── Tasks.dg                # Tasks menu (create, view, manage)
│           ├── Team.dg                 # Team menu (view members)
│           └── Workspace.dg            # Workspace menu (spaces, folders, projects, search)
│
├── Commands/                           # Slash commands
│   └── wrike/
│       ├── Execution_Handler.dg        # /wrike command execution
│       └── Suggestion_Handler.dg       # /wrike command suggestions
│
├── Functions/                          # Function handlers (19 total)
│   ├── addcomment/                     # Add comment to task (Form_Submit_Handler + Form_Change_Handler)
│   ├── assigntask/                     # Assign task to user (Form_Submit_Handler + Form_Change_Handler)
│   ├── completetask/                   # Mark task complete (Form_Submit_Handler)
│   ├── connect/                        # Account connection (Form_Submit_Handler)
│   ├── createfolder/                   # Create Wrike folder (Form_Submit_Handler)
│   ├── createproject/                  # Create Wrike project (Form_Submit_Handler)
│   ├── createspace/                    # Create Wrike space (Form_Submit_Handler)
│   ├── createsubtask/                  # Create subtask under task (Form_Submit_Handler)
│   ├── createtask/                     # Create Wrike task (Form_Submit_Handler)
│   ├── mapchannel/                     # Create channel mapping (Form_Submit_Handler)
│   ├── mapchannelform/                 # Display map channel form (Button_Execution_Handler)
│   ├── searchtasks/                    # Search tasks across workspace (Form_Submit_Handler)
│   ├── switchaccount/                  # Switch Wrike account (Button_Execution_Handler)
│   ├── unmapchannel/                   # Remove channel mapping (Form_Submit_Handler)
│   ├── updatetaskstatus/               # Update task status (Form_Submit_Handler + Form_Change_Handler)
│   ├── viewcontent/                    # Pagination for help menu (Widget_Button_Handler)
│   ├── viewtaskdetails/                # View detailed task information (Form_Submit_Handler)
│   ├── viewtasks/                      # View tasks in folder (Form_Submit_Handler)
│   └── viewworkspace/                  # View workspace overview (Button_Execution_Handler)
│
├── Extension_Handler/                  # Extension-level handlers
│   ├── Incoming_Webhook_Handler.dg     # Process Wrike webhooks
│   └── Link_Handler/
│       └── Preview_handler.dg          # Generate rich previews for Wrike URLs
│
├── Message_Actions/                    # Context menu actions
│   ├── Add_Comment.dg                  # Add message as comment to task
│   ├── Attach_File.dg                  # Attach message as file to task
│   ├── Create_Task.dg                  # Create task from message
│   └── Log_Time.dg                     # Log time from message
│
└── Widgets/                            # Widget displays
    └── Wrike.dg                       # Main widget (Folders, Tasks, Team tabs)
```

## Database Schema

### wrikedb
Stores user account information and default preferences.

| Field | Type | Description |
|-------|------|-------------|
| userid | Text | User's Zoho Cliq ID (Primary Key) |
| accountid | Text | Wrike account ID |
| accountname | Text | Wrike account display name |

### wrikezapikey
Stores webhook tokens for incoming notifications.

| Field | Type | Description |
|-------|------|-------------|
| userid | Text | User's Zoho Cliq ID (Primary Key) |
| zapikey | Text | Webhook authentication token |

### wrikechannelmapping
Stores channel-to-folder mappings with webhook configuration.

| Field | Type | Description |
|-------|------|-------------|
| id | Auto | Auto-generated ID (Primary Key) |
| userid | Text | User's Zoho Cliq ID |
| channelid | Text | Cliq channel ID |
| channelname | Text | Cliq channel name |
| metadata | JSON | `{"wrikefolderid": "...", "webhookid": "...", "events": [...]}` |

## Wrike API Endpoints

The extension integrates with Wrike API v4 using the following endpoints:

### Account & Authentication
- `GET /account` - Get account information

### Folders & Projects
- `GET /folders` - List all folders and projects
- `POST /folders/{folderId}/folders` - Create folder in space
- `GET /folders/{folderId}` - Get folder details

### Tasks
- `GET /folders/{folderId}/tasks` - Get tasks in folder
- `POST /folders/{folderId}/tasks` - Create task
- `GET /tasks/{taskId}` - Get task details
- `PUT /tasks/{taskId}` - Update task (status, assignees, dates, etc.)

### Comments
- `GET /tasks/{taskId}/comments` - Get task comments
- `POST /tasks/{taskId}/comments` - Add comment to task

### Contacts
- `GET /contacts` - List all contacts

### Webhooks
- `POST /webhooks` - Create webhook for folder
- `DELETE /webhooks/{webhookId}` - Delete webhook

## Technical Details

### Deployment Type
**Zoho Platform (Internal Extension)**
- Deployed within your Zoho organization
- Uses Zoho's native database and connection framework
- Webhooks hosted by Zoho Cliq

### Programming Language
**Deluge** - Zoho's proprietary scripting language for Cliq extensions

### Handler Types
- **Form_Submit_Handler.dg** - Process form submissions
- **Form_Change_Handler.dg** - Handle dynamic form field changes
- **Button_Execution_Handler.dg** - Execute button actions
- **Widget_Button_Handler.dg** - Display widget content and handle interactions

### Function Limit
Zoho Cliq extensions have a **20-function limit**. This extension currently uses **19 functions**:
- Form Submit Handlers: 13
- Form Change Handlers: 3
- Button Execution Handlers: 2
- Widget Button Handlers: 1
- **Remaining capacity**: 1 function (5%)

## Troubleshooting

### "Improper function id" Error
**Cause**: Function not uploaded or naming mismatch
**Solution**: Ensure all functions are uploaded with correct names (lowercase, no spaces)

### "Please connect your Wrike account first"
**Cause**: User hasn't authorized Wrike connection
**Solution**: Type `/wrike`, follow the connection flow to authorize Wrike access

### Webhook notifications not appearing
**Cause**: Channel not mapped or webhook token missing
**Solution**:
1. Go to Notifications Menu → Map Channel
2. Generate webhook token when prompted
3. Select folder and events
4. Ensure webhook is created in Wrike

### Empty folders/tasks in widget
**Cause**: No data in Wrike or connection expired
**Solution**:
1. Verify data exists in your Wrike account
2. Reconnect account via Help Menu → Switch Account

## Support & Resources

### Documentation
- **Zoho Cliq Platform**: https://www.zoho.com/cliq/help/platform/
- **Wrike API v4**: https://developers.wrike.com/
- **Deluge Scripting**: https://www.zoho.com/deluge/

### Getting Help
1. Check this README for common issues
2. Review Zoho Cliq extension logs in admin panel
3. Verify Wrike API connection status
4. Contact your Zoho Cliq administrator

## Version History

### v2.0.0 (Current - Enhanced Release)
**Release Date**: December 2024

**New Features**:
- ✨ Complete workspace hierarchy (Spaces → Folders → Projects)
- ✨ Switch Account functionality in Help menu
- ✨ Rich link previews for Wrike task URLs
- ✨ Comprehensive webhook integration with 9 event types
- ✨ Paginated Help menu with banner image
- ✨ Enhanced notification system with channel mapping
- ✨ Message actions for creating tasks from chat

**Improvements**:
- 🔧 Fixed empty button array validation errors in widget
- 🔧 Fixed mapchannelform function with proper ZAPI key handling
- 🔧 Fixed connect function to remove invalid projectid/todolistid fields
- 🔧 Simplified notification menu following Basecamp style patterns
- 🔧 Updated Preview_handler to use Wrike API instead of Basecamp
- 📚 Complete documentation with deployment guide

**Technical**:
- 19/20 functions utilized (95% capacity)
- 5 bot menus for comprehensive navigation
- 4 message actions for quick task operations
- Optimized database schema for metadata storage
- Improved error handling across all functions

### v1.0.0 (Initial MVP Release)
**Release Date**: November 2024

**Features**:
- Core task management (create, view, update, assign, comment)
- Folder creation and organization
- Team member directory
- Settings configuration
- Basic bot menu structure
- 12 core functions

## License

This extension is provided as-is for integration between Wrike and Zoho Cliq. Use it freely within your organization to enhance productivity and collaboration.

## Acknowledgments

Built with:
- Zoho Cliq Platform
- Wrike API v4
- Deluge Scripting Language

---

**Need Help?** Open an issue or contact your Zoho Cliq administrator for assistance with installation and configuration.

**Want to Contribute?** Fork this repository, make improvements, and submit a pull request!
