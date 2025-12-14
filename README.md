# n8n Workflow Templates

Production-ready n8n workflow templates for agencies and freelancers. Import directly into your n8n instance.

![n8n](https://img.shields.io/badge/n8n-Workflows-FF6D5A?style=for-the-badge&logo=n8n)
![Templates](https://img.shields.io/badge/Templates-15+-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

## Quick Start

1. Download any `.json` workflow file
2. Open your n8n instance
3. Go to **Workflows** > **Import from File**
4. Select the downloaded JSON file
5. Configure your credentials
6. Activate!

## Workflow Categories

### Marketing
| Workflow | Description | Integrations |
|----------|-------------|--------------|
| [Lead Capture to CRM](workflows/marketing/lead-capture-crm.json) | Auto-add form leads to CRM | Webhook, Airtable, Slack |
| [Email Sequence Trigger](workflows/marketing/email-sequence.json) | Trigger email sequences on events | Webhook, Gmail, Delay |
| [Social Media Scheduler](workflows/marketing/social-scheduler.json) | Post to multiple platforms | RSS, Twitter, LinkedIn |

### Sales
| Workflow | Description | Integrations |
|----------|-------------|--------------|
| [Lead Scoring Alert](workflows/sales/lead-scoring-alert.json) | Alert sales on hot leads | Webhook, Slack, Email |
| [Meeting Reminder](workflows/sales/meeting-reminder.json) | Auto-remind before meetings | Google Calendar, Email |
| [Quote Follow-up](workflows/sales/quote-followup.json) | Follow up on pending quotes | Schedule, Email |

### Operations
| Workflow | Description | Integrations |
|----------|-------------|--------------|
| [Invoice Reminder](workflows/operations/invoice-reminder.json) | Remind about overdue invoices | Schedule, Google Sheets, Email |
| [Daily Report](workflows/operations/daily-report.json) | Generate daily summary reports | Schedule, Multiple, Slack |
| [Error Monitor](workflows/operations/error-monitor.json) | Alert on system errors | Webhook, Email, Slack |

### Integrations
| Workflow | Description | Integrations |
|----------|-------------|--------------|
| [Webhook to Slack](workflows/integrations/webhook-slack.json) | Generic webhook to Slack | Webhook, Slack |
| [Google Sheets Sync](workflows/integrations/sheets-sync.json) | Sync data between sheets | Google Sheets, Schedule |
| [Airtable to Notion](workflows/integrations/airtable-notion.json) | Sync Airtable to Notion | Airtable, Notion |

## Installation Guide

### Prerequisites
- n8n instance (self-hosted or cloud)
- Required API credentials for each integration

### Setting Up Credentials

1. **Gmail/SMTP**
   - Enable 2FA on Google account
   - Generate App Password
   - Add as "Gmail" credential in n8n

2. **Slack**
   - Create Slack App at api.slack.com
   - Add OAuth scopes: `chat:write`, `channels:read`
   - Install to workspace
   - Copy Bot Token

3. **Airtable**
   - Go to airtable.com/account
   - Generate API key
   - Note your Base ID from URL

4. **Google Sheets**
   - Create Google Cloud project
   - Enable Sheets API
   - Create OAuth credentials
   - Add in n8n

## Customization

Each workflow is designed to be easily customizable:

```
1. Open workflow in n8n
2. Click on any node to edit
3. Modify settings as needed
4. Save and activate
```

### Common Customizations
- Change notification channels
- Modify delay timings
- Add/remove conditions
- Update message templates

## Best Practices

1. **Test First**: Always test workflows in a sandbox environment
2. **Secure Credentials**: Use n8n's built-in credential storage
3. **Monitor Executions**: Check execution history regularly
4. **Error Handling**: Add error workflows for production use
5. **Documentation**: Comment your workflow modifications

## Contributing

Contributions welcome! Please:

1. Fork this repository
2. Create your workflow
3. Add documentation
4. Submit a pull request

## Support

- [n8n Documentation](https://docs.n8n.io)
- [n8n Community](https://community.n8n.io)
- [GitHub Issues](https://github.com/verseaiagents-dev/n8n-workflow-templates/issues)

## License

MIT License - Use freely for personal and commercial projects.

## Author

**Kadir Burak Durmazlar**
- Automation Expert
- n8n Specialist
- Full Stack Developer

---

Star this repo if you find it useful!
