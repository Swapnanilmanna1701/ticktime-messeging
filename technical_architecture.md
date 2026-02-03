# Technical Architecture Document
## TickTime Communications Platform

**Version:** 1.0  
**Date:** February 4, 2026  
**Technical Lead:** TBD  
**Status:** Draft for Review

---

## Table of Contents

1. [System Architecture Overview](#system-architecture-overview)
2. [Technology Stack](#technology-stack)
3. [Application Architecture](#application-architecture)
4. [Database Design](#database-design)
5. [API Design](#api-design)
6. [Infrastructure Architecture](#infrastructure-architecture)
7. [Security Architecture](#security-architecture)
8. [Deployment Strategy](#deployment-strategy)
9. [Monitoring & Observability](#monitoring--observability)
10. [Development Workflow](#development-workflow)

---

## System Architecture Overview

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                             │
├─────────────────────────────────────────────────────────────────┤
│  Next.js Web App  │  Mobile Apps  │  External API Consumers    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      APPLICATION LAYER                           │
├─────────────────────────────────────────────────────────────────┤
│                    Next.js 14 (App Router)                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │  UI Components│  │  API Routes  │  │  Server      │         │
│  │  (React 18)  │  │  (REST)      │  │  Components  │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      SERVICE LAYER                               │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │  Campaign    │  │  Message     │  │  Analytics   │         │
│  │  Service     │  │  Service     │  │  Service     │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │  User/Auth   │  │  Segment     │  │  Template    │         │
│  │  Service     │  │  Service     │  │  Service     │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      CHANNEL ADAPTERS                            │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │  Email       │  │  SMS         │  │  WhatsApp    │         │
│  │  Adapter     │  │  Adapter     │  │  Adapter     │         │
│  │  (SendGrid)  │  │  (Twilio)    │  │  (Meta API)  │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
│  ┌──────────────┐                                               │
│  │  Push        │                                               │
│  │  Adapter     │                                               │
│  │  (FCM/APNs)  │                                               │
│  └──────────────┘                                               │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      DATA LAYER                                  │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │  PostgreSQL  │  │  Redis       │  │  S3          │         │
│  │  (Primary)   │  │  (Cache)     │  │  (Media)     │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      ASYNC PROCESSING                            │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │  Message     │  │  Analytics   │  │  Webhook     │         │
│  │  Queue       │  │  Worker      │  │  Worker      │         │
│  │  (SQS)       │  │              │  │              │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└─────────────────────────────────────────────────────────────────┘
```

### Architecture Principles

1. **Separation of Concerns:** Clear boundaries between UI, business logic, and data layers
2. **Scalability:** Horizontally scalable components with stateless design
3. **Resilience:** Fault tolerance with circuit breakers, retries, and fallbacks
4. **Observability:** Comprehensive logging, metrics, and tracing
5. **Security:** Defense in depth with multiple security layers
6. **Maintainability:** Clean code, consistent patterns, comprehensive documentation

### Architecture Patterns

- **Adapter Pattern:** Channel-specific implementations behind common interface
- **Repository Pattern:** Data access abstraction layer
- **Service Layer:** Business logic encapsulation
- **Queue-Based Processing:** Async message handling with SQS
- **CQRS (Light):** Separate read and write paths for analytics
- **Event-Driven:** Webhook-based event distribution

---

## Technology Stack

### Frontend Stack

```typescript
{
  "framework": "Next.js 14.x",
  "language": "TypeScript 5.x",
  "ui": {
    "library": "React 18.x",
    "components": "shadcn/ui + Tailwind CSS 3.x",
    "forms": "React Hook Form + Zod",
    "tables": "TanStack Table v8",
    "charts": "Recharts / Chart.js",
    "editor": "Tiptap (rich text)",
    "state": "Zustand / React Query"
  },
  "testing": {
    "unit": "Jest + React Testing Library",
    "e2e": "Playwright",
    "types": "TypeScript strict mode"
  }
}
```

### Backend Stack

```typescript
{
  "runtime": "Node.js 20.x LTS",
  "framework": "Next.js 14 API Routes",
  "language": "TypeScript 5.x",
  "database": {
    "primary": "PostgreSQL 15+",
    "orm": "Prisma 5.x",
    "migrations": "Prisma Migrate",
    "cache": "Redis 7.x"
  },
  "queue": "AWS SQS / BullMQ",
  "storage": "AWS S3",
  "authentication": "NextAuth.js v5 / Auth0",
  "validation": "Zod",
  "testing": "Jest + Supertest"
}
```

### Communication Providers

```typescript
{
  "email": {
    "primary": "SendGrid",
    "alternatives": ["AWS SES", "Mailgun"]
  },
  "sms": {
    "primary": "Twilio",
    "alternatives": ["AWS SNS", "Vonage"]
  },
  "whatsapp": {
    "provider": "Meta WhatsApp Cloud API",
    "reference": "Receevi architecture"
  },
  "push": {
    "android": "Firebase Cloud Messaging",
    "ios": "Apple Push Notification Service"
  }
}
```

### Infrastructure & DevOps

```typescript
{
  "hosting": {
    "frontend": "Vercel (preferred) / AWS ECS",
    "database": "AWS RDS PostgreSQL / Supabase",
    "cache": "AWS ElastiCache Redis",
    "storage": "AWS S3",
    "cdn": "Cloudflare / CloudFront"
  },
  "cicd": "GitHub Actions",
  "monitoring": {
    "apm": "Datadog / New Relic",
    "logs": "CloudWatch / Datadog",
    "errors": "Sentry",
    "uptime": "Pingdom / UptimeRobot"
  },
  "iac": "Terraform / AWS CDK"
}
```

---

## Application Architecture

### Project Structure

```
ticktime-communications/
├── app/                          # Next.js 14 App Router
│   ├── (auth)/                   # Authentication routes
│   │   ├── login/
│   │   ├── signup/
│   │   └── layout.tsx
│   ├── (dashboard)/              # Protected dashboard routes
│   │   ├── campaigns/
│   │   │   ├── page.tsx
│   │   │   ├── [id]/
│   │   │   ├── create/
│   │   │   └── layout.tsx
│   │   ├── contacts/
│   │   ├── analytics/
│   │   ├── templates/
│   │   └── settings/
│   ├── api/                      # API routes
│   │   ├── campaigns/
│   │   ├── messages/
│   │   ├── contacts/
│   │   ├── segments/
│   │   ├── analytics/
│   │   ├── webhooks/
│   │   │   ├── whatsapp/
│   │   │   ├── sendgrid/
│   │   │   └── twilio/
│   │   └── auth/
│   ├── layout.tsx                # Root layout
│   ├── page.tsx                  # Landing page
│   └── globals.css
│
├── components/                   # React components
│   ├── ui/                       # shadcn/ui components
│   ├── campaigns/
│   ├── contacts/
│   ├── analytics/
│   ├── templates/
│   └── shared/
│
├── lib/                          # Core library code
│   ├── services/                 # Business logic services
│   │   ├── campaign-service.ts
│   │   ├── message-service.ts
│   │   ├── segment-service.ts
│   │   ├── analytics-service.ts
│   │   ├── user-service.ts
│   │   └── template-service.ts
│   ├── adapters/                 # Channel adapters
│   │   ├── email/
│   │   │   ├── sendgrid-adapter.ts
│   │   │   ├── ses-adapter.ts
│   │   │   └── email-adapter.interface.ts
│   │   ├── sms/
│   │   │   ├── twilio-adapter.ts
│   │   │   ├── sns-adapter.ts
│   │   │   └── sms-adapter.interface.ts
│   │   ├── whatsapp/
│   │   │   ├── meta-api-adapter.ts
│   │   │   └── whatsapp-adapter.interface.ts
│   │   └── push/
│   │       ├── fcm-adapter.ts
│   │       ├── apns-adapter.ts
│   │       └── push-adapter.interface.ts
│   ├── db/                       # Database
│   │   ├── prisma.ts
│   │   └── repositories/
│   │       ├── campaign-repository.ts
│   │       ├── message-repository.ts
│   │       ├── contact-repository.ts
│   │       └── segment-repository.ts
│   ├── queue/                    # Queue management
│   │   ├── message-queue.ts
│   │   ├── analytics-queue.ts
│   │   └── webhook-queue.ts
│   ├── auth/                     # Authentication
│   │   ├── auth-config.ts
│   │   └── permissions.ts
│   ├── utils/                    # Utility functions
│   │   ├── validation.ts
│   │   ├── formatting.ts
│   │   └── encryption.ts
│   └── types/                    # TypeScript types
│       ├── campaign.types.ts
│       ├── message.types.ts
│       ├── contact.types.ts
│       └── analytics.types.ts
│
├── prisma/                       # Prisma ORM
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.ts
│
├── public/                       # Static assets
│   ├── images/
│   └── fonts/
│
├── workers/                      # Background workers
│   ├── message-worker.ts
│   ├── analytics-worker.ts
│   └── webhook-worker.ts
│
├── scripts/                      # Utility scripts
│   ├── setup-db.ts
│   ├── seed-data.ts
│   └── migrate.ts
│
├── tests/                        # Test files
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
├── docs/                         # Documentation
│   ├── api/
│   ├── architecture/
│   └── guides/
│
├── .github/                      # GitHub configuration
│   └── workflows/
│       ├── ci.yml
│       └── deploy.yml
│
├── .env.example                  # Environment variables template
├── .eslintrc.json
├── .prettierrc
├── next.config.js
├── tsconfig.json
├── package.json
├── docker-compose.yml            # Local development
└── README.md
```

### Core Services Architecture

#### 1. Campaign Service

```typescript
// lib/services/campaign-service.ts

import { prisma } from '@/lib/db/prisma';
import { messageQueue } from '@/lib/queue/message-queue';
import { Campaign, CampaignStatus, ChannelType } from '@/lib/types/campaign.types';

export class CampaignService {
  /**
   * Create a new campaign
   */
  async createCampaign(data: CreateCampaignInput): Promise<Campaign> {
    const campaign = await prisma.campaign.create({
      data: {
        name: data.name,
        description: data.description,
        channels: data.channels,
        segmentId: data.segmentId,
        content: data.content,
        scheduledAt: data.scheduledAt,
        status: CampaignStatus.DRAFT,
        userId: data.userId,
      },
      include: {
        segment: true,
        messages: true,
      },
    });

    return campaign;
  }

  /**
   * Schedule campaign for sending
   */
  async scheduleCampaign(campaignId: string): Promise<Campaign> {
    const campaign = await prisma.campaign.findUnique({
      where: { id: campaignId },
      include: { segment: true },
    });

    if (!campaign) {
      throw new Error('Campaign not found');
    }

    // Get contacts from segment
    const contacts = await this.getSegmentContacts(campaign.segmentId);

    // Create messages for each contact and channel
    const messages = [];
    for (const channel of campaign.channels) {
      for (const contact of contacts) {
        messages.push({
          campaignId: campaign.id,
          contactId: contact.id,
          channel,
          status: 'pending',
          scheduledAt: campaign.scheduledAt,
        });
      }
    }

    // Bulk create messages
    await prisma.message.createMany({ data: messages });

    // Update campaign status
    const updated = await prisma.campaign.update({
      where: { id: campaignId },
      data: { status: CampaignStatus.SCHEDULED },
    });

    // Queue messages for sending
    await this.queueMessages(campaignId);

    return updated;
  }

  /**
   * Queue messages for async processing
   */
  private async queueMessages(campaignId: string): Promise<void> {
    const messages = await prisma.message.findMany({
      where: { campaignId, status: 'pending' },
      include: { contact: true, campaign: true },
    });

    for (const message of messages) {
      await messageQueue.add('send-message', {
        messageId: message.id,
        channel: message.channel,
        recipient: message.contact,
        content: message.campaign.content[message.channel],
        scheduledAt: message.scheduledAt,
      });
    }
  }

  /**
   * Get campaign analytics
   */
  async getCampaignAnalytics(campaignId: string): Promise<CampaignAnalytics> {
    const messages = await prisma.message.findMany({
      where: { campaignId },
    });

    return {
      total: messages.length,
      sent: messages.filter(m => m.status === 'sent').length,
      delivered: messages.filter(m => m.status === 'delivered').length,
      opened: messages.filter(m => m.opened).length,
      clicked: messages.filter(m => m.clicked).length,
      failed: messages.filter(m => m.status === 'failed').length,
      deliveryRate: this.calculateRate(messages, 'delivered'),
      openRate: this.calculateRate(messages, 'opened'),
      clickRate: this.calculateRate(messages, 'clicked'),
    };
  }

  private calculateRate(messages: Message[], field: string): number {
    const delivered = messages.filter(m => m.status === 'delivered').length;
    if (delivered === 0) return 0;
    
    const count = messages.filter(m => m[field]).length;
    return (count / delivered) * 100;
  }
}
```

#### 2. Message Service

```typescript
// lib/services/message-service.ts

import { EmailAdapter } from '@/lib/adapters/email/email-adapter.interface';
import { SMSAdapter } from '@/lib/adapters/sms/sms-adapter.interface';
import { WhatsAppAdapter } from '@/lib/adapters/whatsapp/whatsapp-adapter.interface';
import { PushAdapter } from '@/lib/adapters/push/push-adapter.interface';

export class MessageService {
  constructor(
    private emailAdapter: EmailAdapter,
    private smsAdapter: SMSAdapter,
    private whatsappAdapter: WhatsAppAdapter,
    private pushAdapter: PushAdapter,
  ) {}

  /**
   * Send message through appropriate channel
   */
  async sendMessage(message: Message): Promise<SendResult> {
    try {
      let result: SendResult;

      switch (message.channel) {
        case ChannelType.EMAIL:
          result = await this.sendEmail(message);
          break;
        case ChannelType.SMS:
          result = await this.sendSMS(message);
          break;
        case ChannelType.WHATSAPP:
          result = await this.sendWhatsApp(message);
          break;
        case ChannelType.PUSH:
          result = await this.sendPush(message);
          break;
        default:
          throw new Error(`Unsupported channel: ${message.channel}`);
      }

      // Update message status
      await prisma.message.update({
        where: { id: message.id },
        data: {
          status: result.success ? 'sent' : 'failed',
          externalId: result.messageId,
          sentAt: new Date(),
          error: result.error,
        },
      });

      return result;
    } catch (error) {
      await this.handleSendError(message.id, error);
      throw error;
    }
  }

  /**
   * Send email via adapter
   */
  private async sendEmail(message: Message): Promise<SendResult> {
    const { contact, campaign } = message;
    const content = campaign.content[ChannelType.EMAIL];

    return await this.emailAdapter.send({
      to: contact.email,
      subject: this.renderTemplate(content.subject, contact),
      html: this.renderTemplate(content.body, contact),
      from: campaign.fromEmail || process.env.DEFAULT_FROM_EMAIL,
      trackOpens: true,
      trackClicks: true,
      tags: [`campaign:${campaign.id}`],
    });
  }

  /**
   * Send SMS via adapter
   */
  private async sendSMS(message: Message): Promise<SendResult> {
    const { contact, campaign } = message;
    const content = campaign.content[ChannelType.SMS];

    return await this.smsAdapter.send({
      to: contact.phone,
      body: this.renderTemplate(content.body, contact),
      from: campaign.fromPhone || process.env.DEFAULT_FROM_PHONE,
    });
  }

  /**
   * Send WhatsApp message via adapter
   */
  private async sendWhatsApp(message: Message): Promise<SendResult> {
    const { contact, campaign } = message;
    const content = campaign.content[ChannelType.WHATSAPP];

    return await this.whatsappAdapter.send({
      to: contact.whatsappNumber,
      type: content.type, // text, image, video, document
      content: content.body,
      template: content.templateName,
      templateParams: this.extractTemplateParams(content, contact),
    });
  }

  /**
   * Send push notification via adapter
   */
  private async sendPush(message: Message): Promise<SendResult> {
    const { contact, campaign } = message;
    const content = campaign.content[ChannelType.PUSH];

    return await this.pushAdapter.send({
      tokens: contact.pushTokens,
      title: this.renderTemplate(content.title, contact),
      body: this.renderTemplate(content.body, contact),
      data: content.data,
      image: content.imageUrl,
      deepLink: content.deepLink,
    });
  }

  /**
   * Render template with contact variables
   */
  private renderTemplate(template: string, contact: Contact): string {
    return template
      .replace(/\{\{firstName\}\}/g, contact.firstName || '')
      .replace(/\{\{lastName\}\}/g, contact.lastName || '')
      .replace(/\{\{email\}\}/g, contact.email || '')
      .replace(/\{\{company\}\}/g, contact.company || '');
    // Add more merge tags as needed
  }

  /**
   * Handle send errors with retry logic
   */
  private async handleSendError(messageId: string, error: any): Promise<void> {
    const message = await prisma.message.findUnique({
      where: { id: messageId },
    });

    const retryCount = message.retryCount || 0;
    const maxRetries = 3;

    if (retryCount < maxRetries) {
      // Exponential backoff
      const delay = Math.pow(2, retryCount) * 1000;
      
      await prisma.message.update({
        where: { id: messageId },
        data: {
          status: 'retry',
          retryCount: retryCount + 1,
          nextRetryAt: new Date(Date.now() + delay),
        },
      });

      // Re-queue for retry
      setTimeout(() => {
        messageQueue.add('send-message', { messageId });
      }, delay);
    } else {
      await prisma.message.update({
        where: { id: messageId },
        data: {
          status: 'failed',
          error: error.message,
        },
      });
    }
  }

  /**
   * Track message event (open, click)
   */
  async trackEvent(
    messageId: string,
    event: 'opened' | 'clicked',
    metadata?: Record<string, any>
  ): Promise<void> {
    const update: any = {
      [event]: true,
      [`${event}At`]: new Date(),
    };

    if (event === 'clicked' && metadata?.url) {
      update.clickedUrl = metadata.url;
    }

    await prisma.message.update({
      where: { id: messageId },
      data: update,
    });

    // Queue analytics processing
    await analyticsQueue.add('process-event', {
      messageId,
      event,
      metadata,
      timestamp: new Date(),
    });
  }
}
```

#### 3. Segment Service

```typescript
// lib/services/segment-service.ts

export class SegmentService {
  /**
   * Create audience segment with dynamic rules
   */
  async createSegment(data: CreateSegmentInput): Promise<Segment> {
    const segment = await prisma.segment.create({
      data: {
        name: data.name,
        description: data.description,
        rules: data.rules,
        userId: data.userId,
      },
    });

    // Calculate segment size
    const size = await this.calculateSegmentSize(segment.id);
    
    await prisma.segment.update({
      where: { id: segment.id },
      data: { size },
    });

    return segment;
  }

  /**
   * Get contacts matching segment rules
   */
  async getSegmentContacts(segmentId: string): Promise<Contact[]> {
    const segment = await prisma.segment.findUnique({
      where: { id: segmentId },
    });

    if (!segment) {
      throw new Error('Segment not found');
    }

    // Build dynamic query from rules
    const query = this.buildSegmentQuery(segment.rules);
    
    return await prisma.contact.findMany({
      where: query,
    });
  }

  /**
   * Build Prisma query from segment rules
   */
  private buildSegmentQuery(rules: SegmentRule[]): any {
    const query: any = { AND: [] };

    for (const rule of rules) {
      switch (rule.operator) {
        case 'equals':
          query.AND.push({ [rule.field]: rule.value });
          break;
        case 'contains':
          query.AND.push({ [rule.field]: { contains: rule.value } });
          break;
        case 'startsWith':
          query.AND.push({ [rule.field]: { startsWith: rule.value } });
          break;
        case 'greaterThan':
          query.AND.push({ [rule.field]: { gt: rule.value } });
          break;
        case 'lessThan':
          query.AND.push({ [rule.field]: { lt: rule.value } });
          break;
        case 'in':
          query.AND.push({ [rule.field]: { in: rule.value } });
          break;
        case 'notIn':
          query.AND.push({ [rule.field]: { notIn: rule.value } });
          break;
      }
    }

    return query;
  }

  /**
   * Calculate segment size without fetching all records
   */
  private async calculateSegmentSize(segmentId: string): Promise<number> {
    const segment = await prisma.segment.findUnique({
      where: { id: segmentId },
    });

    const query = this.buildSegmentQuery(segment.rules);
    
    return await prisma.contact.count({ where: query });
  }
}
```

### Channel Adapters

#### Email Adapter (SendGrid)

```typescript
// lib/adapters/email/sendgrid-adapter.ts

import sgMail from '@sendgrid/mail';
import { EmailAdapter, SendEmailParams, SendResult } from './email-adapter.interface';

export class SendGridAdapter implements EmailAdapter {
  constructor(apiKey: string) {
    sgMail.setApiKey(apiKey);
  }

  async send(params: SendEmailParams): Promise<SendResult> {
    try {
      const msg = {
        to: params.to,
        from: params.from,
        subject: params.subject,
        html: params.html,
        text: params.text,
        trackingSettings: {
          clickTracking: { enable: params.trackClicks ?? true },
          openTracking: { enable: params.trackOpens ?? true },
        },
        customArgs: {
          messageId: params.messageId,
          campaignId: params.campaignId,
        },
      };

      const [response] = await sgMail.send(msg);
      
      return {
        success: true,
        messageId: response.headers['x-message-id'],
        provider: 'sendgrid',
      };
    } catch (error) {
      return {
        success: false,
        error: error.message,
        provider: 'sendgrid',
      };
    }
  }

  async sendBulk(messages: SendEmailParams[]): Promise<SendResult[]> {
    const results = await Promise.allSettled(
      messages.map(msg => this.send(msg))
    );

    return results.map((result, index) => {
      if (result.status === 'fulfilled') {
        return result.value;
      } else {
        return {
          success: false,
          error: result.reason.message,
          provider: 'sendgrid',
        };
      }
    });
  }

  async verifyDomain(domain: string): Promise<boolean> {
    // Implementation for domain verification
    return true;
  }
}
```

#### SMS Adapter (Twilio)

```typescript
// lib/adapters/sms/twilio-adapter.ts

import twilio from 'twilio';
import { SMSAdapter, SendSMSParams, SendResult } from './sms-adapter.interface';

export class TwilioAdapter implements SMSAdapter {
  private client: twilio.Twilio;

  constructor(accountSid: string, authToken: string) {
    this.client = twilio(accountSid, authToken);
  }

  async send(params: SendSMSParams): Promise<SendResult> {
    try {
      const message = await this.client.messages.create({
        body: params.body,
        to: params.to,
        from: params.from,
        statusCallback: params.webhookUrl,
      });

      return {
        success: true,
        messageId: message.sid,
        provider: 'twilio',
      };
    } catch (error) {
      return {
        success: false,
        error: error.message,
        provider: 'twilio',
      };
    }
  }

  async getStatus(messageId: string): Promise<string> {
    const message = await this.client.messages(messageId).fetch();
    return message.status;
  }

  async handleOptOut(phoneNumber: string): Promise<void> {
    // Mark contact as opted out in database
    await prisma.contact.updateMany({
      where: { phone: phoneNumber },
      data: { smsOptOut: true },
    });
  }
}
```

#### WhatsApp Adapter (Meta Cloud API)

```typescript
// lib/adapters/whatsapp/meta-api-adapter.ts

import axios from 'axios';
import { WhatsAppAdapter, SendWhatsAppParams, SendResult } from './whatsapp-adapter.interface';

export class MetaWhatsAppAdapter implements WhatsAppAdapter {
  private apiUrl = 'https://graph.facebook.com/v18.0';
  private phoneNumberId: string;
  private accessToken: string;

  constructor(phoneNumberId: string, accessToken: string) {
    this.phoneNumberId = phoneNumberId;
    this.accessToken = accessToken;
  }

  async send(params: SendWhatsAppParams): Promise<SendResult> {
    try {
      const payload = this.buildPayload(params);
      
      const response = await axios.post(
        `${this.apiUrl}/${this.phoneNumberId}/messages`,
        payload,
        {
          headers: {
            'Authorization': `Bearer ${this.accessToken}`,
            'Content-Type': 'application/json',
          },
        }
      );

      return {
        success: true,
        messageId: response.data.messages[0].id,
        provider: 'whatsapp',
      };
    } catch (error) {
      return {
        success: false,
        error: error.response?.data?.error?.message || error.message,
        provider: 'whatsapp',
      };
    }
  }

  private buildPayload(params: SendWhatsAppParams): any {
    const payload: any = {
      messaging_product: 'whatsapp',
      recipient_type: 'individual',
      to: params.to,
    };

    if (params.template) {
      // Use approved template
      payload.type = 'template';
      payload.template = {
        name: params.templateName,
        language: { code: params.language || 'en' },
        components: this.buildTemplateComponents(params.templateParams),
      };
    } else {
      // Direct message (text, image, etc.)
      payload.type = params.type;
      
      switch (params.type) {
        case 'text':
          payload.text = { body: params.content };
          break;
        case 'image':
          payload.image = { link: params.mediaUrl, caption: params.caption };
          break;
        case 'video':
          payload.video = { link: params.mediaUrl, caption: params.caption };
          break;
        case 'document':
          payload.document = { link: params.mediaUrl, filename: params.filename };
          break;
      }
    }

    return payload;
  }

  private buildTemplateComponents(params: any[]): any[] {
    if (!params) return [];
    
    return [
      {
        type: 'body',
        parameters: params.map(p => ({
          type: 'text',
          text: p,
        })),
      },
    ];
  }

  async handleWebhook(payload: any): Promise<void> {
    // Process incoming webhooks from WhatsApp
    const entry = payload.entry?.[0];
    const changes = entry?.changes?.[0];
    const value = changes?.value;

    if (value?.statuses) {
      // Message status update
      for (const status of value.statuses) {
        await this.updateMessageStatus(status.id, status.status);
      }
    }

    if (value?.messages) {
      // Incoming message
      for (const message of value.messages) {
        await this.handleIncomingMessage(message);
      }
    }
  }

  private async updateMessageStatus(messageId: string, status: string): Promise<void> {
    const statusMap = {
      sent: 'sent',
      delivered: 'delivered',
      read: 'opened',
      failed: 'failed',
    };

    await prisma.message.updateMany({
      where: { externalId: messageId },
      data: { status: statusMap[status] },
    });
  }

  private async handleIncomingMessage(message: any): Promise<void> {
    // Store incoming message and trigger appropriate response
    await prisma.incomingMessage.create({
      data: {
        externalId: message.id,
        from: message.from,
        type: message.type,
        content: message.text?.body || message.caption,
        timestamp: new Date(parseInt(message.timestamp) * 1000),
      },
    });
  }
}
```

#### Push Notification Adapter (FCM)

```typescript
// lib/adapters/push/fcm-adapter.ts

import admin from 'firebase-admin';
import { PushAdapter, SendPushParams, SendResult } from './push-adapter.interface';

export class FCMAdapter implements PushAdapter {
  constructor(serviceAccount: any) {
    if (!admin.apps.length) {
      admin.initializeApp({
        credential: admin.credential.cert(serviceAccount),
      });
    }
  }

  async send(params: SendPushParams): Promise<SendResult> {
    try {
      const message = {
        notification: {
          title: params.title,
          body: params.body,
          imageUrl: params.image,
        },
        data: params.data,
        android: {
          priority: 'high' as const,
          notification: {
            clickAction: params.deepLink,
          },
        },
        apns: {
          payload: {
            aps: {
              'mutable-content': 1,
            },
          },
        },
        tokens: params.tokens,
      };

      const response = await admin.messaging().sendMulticast(message);

      return {
        success: response.successCount > 0,
        messageId: response.responses[0]?.messageId,
        provider: 'fcm',
        failureCount: response.failureCount,
      };
    } catch (error) {
      return {
        success: false,
        error: error.message,
        provider: 'fcm',
      };
    }
  }

  async sendToTopic(topic: string, params: SendPushParams): Promise<SendResult> {
    try {
      const message = {
        notification: {
          title: params.title,
          body: params.body,
        },
        topic,
      };

      const messageId = await admin.messaging().send(message);

      return {
        success: true,
        messageId,
        provider: 'fcm',
      };
    } catch (error) {
      return {
        success: false,
        error: error.message,
        provider: 'fcm',
      };
    }
  }
}
```

---

## Database Design

### Prisma Schema

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// Users & Authentication
model User {
  id            String    @id @default(cuid())
  email         String    @unique
  name          String?
  password      String
  role          Role      @default(USER)
  teamId        String?
  team          Team?     @relation(fields: [teamId], references: [id])
  campaigns     Campaign[]
  segments      Segment[]
  templates     Template[]
  apiKeys       ApiKey[]
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt

  @@index([email])
  @@index([teamId])
}

enum Role {
  ADMIN
  USER
  VIEWER
}

model Team {
  id          String   @id @default(cuid())
  name        String
  users       User[]
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}

// Contacts
model Contact {
  id                String    @id @default(cuid())
  email             String?
  phone             String?
  whatsappNumber    String?
  pushTokens        String[]
  firstName         String?
  lastName          String?
  company           String?
  customFields      Json?
  tags              String[]
  emailOptOut       Boolean   @default(false)
  smsOptOut         Boolean   @default(false)
  whatsappOptOut    Boolean   @default(false)
  pushOptOut        Boolean   @default(false)
  messages          Message[]
  createdAt         DateTime  @default(now())
  updatedAt         DateTime  @updatedAt

  @@index([email])
  @@index([phone])
  @@index([whatsappNumber])
}

// Segments
model Segment {
  id          String     @id @default(cuid())
  name        String
  description String?
  rules       Json       // Segment rules in JSON format
  size        Int        @default(0)
  userId      String
  user        User       @relation(fields: [userId], references: [id])
  campaigns   Campaign[]
  createdAt   DateTime   @default(now())
  updatedAt   DateTime   @updatedAt

  @@index([userId])
}

// Campaigns
model Campaign {
  id            String         @id @default(cuid())
  name          String
  description   String?
  channels      ChannelType[]
  content       Json           // Channel-specific content
  status        CampaignStatus @default(DRAFT)
  segmentId     String
  segment       Segment        @relation(fields: [segmentId], references: [id])
  scheduledAt   DateTime?
  sentAt        DateTime?
  userId        String
  user          User           @relation(fields: [userId], references: [id])
  messages      Message[]
  analytics     Json?          // Aggregated analytics
  createdAt     DateTime       @default(now())
  updatedAt     DateTime       @updatedAt

  @@index([userId])
  @@index([segmentId])
  @@index([status])
  @@index([scheduledAt])
}

enum ChannelType {
  EMAIL
  SMS
  WHATSAPP
  PUSH
}

enum CampaignStatus {
  DRAFT
  SCHEDULED
  SENDING
  SENT
  PAUSED
  CANCELLED
}

// Messages
model Message {
  id            String      @id @default(cuid())
  campaignId    String
  campaign      Campaign    @relation(fields: [campaignId], references: [id])
  contactId     String
  contact       Contact     @relation(fields: [contactId], references: [id])
  channel       ChannelType
  status        MessageStatus @default(PENDING)
  externalId    String?     // Provider message ID
  content       Json?       // Message content
  scheduledAt   DateTime?
  sentAt        DateTime?
  deliveredAt   DateTime?
  openedAt      DateTime?
  clickedAt     DateTime?
  opened        Boolean     @default(false)
  clicked       Boolean     @default(false)
  clickedUrl    String?
  bounced       Boolean     @default(false)
  complained    Boolean     @default(false)
  retryCount    Int         @default(0)
  nextRetryAt   DateTime?
  error         String?
  createdAt     DateTime    @default(now())
  updatedAt     DateTime    @updatedAt

  @@index([campaignId])
  @@index([contactId])
  @@index([channel])
  @@index([status])
  @@index([scheduledAt])
  @@index([externalId])
}

enum MessageStatus {
  PENDING
  SENDING
  SENT
  DELIVERED
  OPENED
  CLICKED
  BOUNCED
  FAILED
  RETRY
}

// Incoming Messages (for WhatsApp, SMS)
model IncomingMessage {
  id          String      @id @default(cuid())
  externalId  String      @unique
  from        String
  channel     ChannelType
  type        String      // text, image, video, etc.
  content     String?
  mediaUrl    String?
  timestamp   DateTime
  processed   Boolean     @default(false)
  createdAt   DateTime    @default(now())

  @@index([from])
  @@index([channel])
  @@index([processed])
}

// Templates
model Template {
  id          String      @id @default(cuid())
  name        String
  description String?
  channel     ChannelType
  content     Json        // Template content
  variables   String[]    // Available merge tags
  userId      String
  user        User        @relation(fields: [userId], references: [id])
  createdAt   DateTime    @default(now())
  updatedAt   DateTime    @updatedAt

  @@index([userId])
  @@index([channel])
}

// API Keys
model ApiKey {
  id          String   @id @default(cuid())
  name        String
  key         String   @unique
  userId      String
  user        User     @relation(fields: [userId], references: [id])
  lastUsedAt  DateTime?
  createdAt   DateTime @default(now())

  @@index([userId])
  @@index([key])
}

// Webhooks
model Webhook {
  id          String   @id @default(cuid())
  url         String
  events      String[] // Array of event types to subscribe to
  secret      String   // For signature verification
  active      Boolean  @default(true)
  lastSuccess DateTime?
  lastFailure DateTime?
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  @@index([active])
}

// Analytics Events (time-series data)
model AnalyticsEvent {
  id          String      @id @default(cuid())
  messageId   String
  campaignId  String
  contactId   String
  event       String      // opened, clicked, bounced, etc.
  metadata    Json?
  timestamp   DateTime    @default(now())

  @@index([messageId])
  @@index([campaignId])
  @@index([timestamp])
}
```

### Database Indexes Strategy

- **Primary Keys:** All tables use `cuid()` for globally unique IDs
- **Foreign Keys:** Indexed for join performance
- **Query Patterns:** Indexes on frequently filtered columns (status, timestamps, channels)
- **Composite Indexes:** For complex queries (e.g., userId + createdAt)
- **Text Search:** Consider pg_trgm extension for contact search

---

## API Design

### API Structure

```
Base URL: https://api.ticktime.media/v1

Authentication: Bearer token (JWT)
Content-Type: application/json
```

### Authentication Endpoints

```typescript
POST   /api/auth/register       # Register new user
POST   /api/auth/login          # Login and get JWT token
POST   /api/auth/refresh        # Refresh expired token
POST   /api/auth/logout         # Logout and invalidate token
POST   /api/auth/reset-password # Request password reset
```

### Campaign Endpoints

```typescript
GET    /api/campaigns               # List all campaigns
GET    /api/campaigns/:id           # Get campaign details
POST   /api/campaigns               # Create new campaign
PUT    /api/campaigns/:id           # Update campaign
DELETE /api/campaigns/:id           # Delete campaign
POST   /api/campaigns/:id/schedule  # Schedule campaign
POST   /api/campaigns/:id/send      # Send campaign immediately
GET    /api/campaigns/:id/analytics # Get campaign analytics
POST   /api/campaigns/:id/clone     # Clone campaign
```

### Message Endpoints

```typescript
GET    /api/messages                 # List messages with filters
GET    /api/messages/:id             # Get message details
POST   /api/messages/send            # Send individual message
GET    /api/messages/:id/events      # Get message events
POST   /api/messages/:id/retry       # Retry failed message
```

### Contact Endpoints

```typescript
GET    /api/contacts                 # List contacts
GET    /api/contacts/:id             # Get contact details
POST   /api/contacts                 # Create contact
PUT    /api/contacts/:id             # Update contact
DELETE /api/contacts/:id             # Delete contact
POST   /api/contacts/import          # Bulk import contacts
POST   /api/contacts/:id/opt-out     # Handle opt-out
GET    /api/contacts/:id/history     # Get message history
```

### Segment Endpoints

```typescript
GET    /api/segments                 # List segments
GET    /api/segments/:id             # Get segment details
POST   /api/segments                 # Create segment
PUT    /api/segments/:id             # Update segment
DELETE /api/segments/:id             # Delete segment
GET    /api/segments/:id/contacts    # Get contacts in segment
GET    /api/segments/:id/size        # Get segment size
POST   /api/segments/:id/preview     # Preview segment contacts
```

### Template Endpoints

```typescript
GET    /api/templates                # List templates
GET    /api/templates/:id            # Get template details
POST   /api/templates                # Create template
PUT    /api/templates/:id            # Update template
DELETE /api/templates/:id            # Delete template
POST   /api/templates/:id/preview    # Preview rendered template
```

### Analytics Endpoints

```typescript
GET    /api/analytics/dashboard      # Get dashboard metrics
GET    /api/analytics/campaigns/:id  # Get campaign analytics
GET    /api/analytics/channels       # Get channel performance
GET    /api/analytics/trends         # Get trend data
POST   /api/analytics/export         # Export analytics data
```

### Webhook Endpoints

```typescript
POST   /api/webhooks/sendgrid        # SendGrid webhook handler
POST   /api/webhooks/twilio          # Twilio webhook handler
POST   /api/webhooks/whatsapp        # WhatsApp webhook handler
GET    /api/webhooks/whatsapp        # WhatsApp verification
POST   /api/webhooks/fcm             # FCM delivery reports
```

### Example API Request/Response

```typescript
// POST /api/campaigns
// Request
{
  "name": "Welcome Campaign",
  "description": "Onboard new influencers",
  "channels": ["EMAIL", "WHATSAPP"],
  "segmentId": "seg_123",
  "content": {
    "EMAIL": {
      "subject": "Welcome to TickTime, {{firstName}}!",
      "body": "<html>...</html>",
      "from": "welcome@ticktime.media"
    },
    "WHATSAPP": {
      "templateName": "welcome_template",
      "language": "en",
      "templateParams": ["{{firstName}}"]
    }
  },
  "scheduledAt": "2026-02-05T10:00:00Z"
}

// Response
{
  "id": "cam_456",
  "name": "Welcome Campaign",
  "status": "SCHEDULED",
  "segmentId": "seg_123",
  "estimatedRecipients": 1500,
  "scheduledAt": "2026-02-05T10:00:00Z",
  "createdAt": "2026-02-04T15:30:00Z",
  "updatedAt": "2026-02-04T15:30:00Z"
}
```

### Error Response Format

```typescript
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request parameters",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      }
    ]
  },
  "requestId": "req_789"
}
```

---

## Infrastructure Architecture

### Deployment Architecture (AWS)

```
┌─────────────────────────────────────────────────────────────────┐
│                         CloudFront CDN                           │
│                    (Static Assets + Caching)                     │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Application Load Balancer                    │
│                      (SSL Termination)                           │
└─────────────────────────────────────────────────────────────────┘
                              │
            ┌─────────────────┼─────────────────┐
            ▼                 ▼                 ▼
    ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
    │   ECS Task   │  │   ECS Task   │  │   ECS Task   │
    │  (Next.js)   │  │  (Next.js)   │  │  (Next.js)   │
    │  Container   │  │  Container   │  │  Container   │
    └──────────────┘  └──────────────┘  └──────────────┘
            │                 │                 │
            └─────────────────┼─────────────────┘
                              │
         ┌────────────────────┼────────────────────┐
         ▼                    ▼                    ▼
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│   RDS PostgreSQL │  │  ElastiCache     │  │   S3 Bucket      │
│   (Multi-AZ)     │  │  Redis           │  │   (Media Files)  │
└──────────────────┘  └──────────────────┘  └──────────────────┘
         │
         ▼
┌──────────────────┐
│   Read Replica   │
│   (Analytics)    │
└──────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                     Async Processing Layer                       │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │   SQS Queue  │  │  Lambda      │  │  Lambda      │         │
│  │   Messages   │──▶│  Message     │  │  Analytics   │         │
│  │              │  │  Worker      │  │  Worker      │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└─────────────────────────────────────────────────────────────────┘
```

### Environment Configuration

```env
# .env.example

# Application
NODE_ENV=production
NEXT_PUBLIC_APP_URL=https://app.ticktime.media
API_URL=https://api.ticktime.media

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/ticktime
REDIS_URL=redis://localhost:6379

# Authentication
JWT_SECRET=your-secret-key
JWT_EXPIRES_IN=1h
NEXTAUTH_URL=https://app.ticktime.media
NEXTAUTH_SECRET=your-nextauth-secret

# Email (SendGrid)
SENDGRID_API_KEY=SG.xxx
DEFAULT_FROM_EMAIL=noreply@ticktime.media
DEFAULT_FROM_NAME=TickTime Media

# SMS (Twilio)
TWILIO_ACCOUNT_SID=ACxxx
TWILIO_AUTH_TOKEN=xxx
DEFAULT_FROM_PHONE=+1234567890

# WhatsApp (Meta)
WHATSAPP_PHONE_NUMBER_ID=xxx
WHATSAPP_ACCESS_TOKEN=xxx
WHATSAPP_WEBHOOK_VERIFY_TOKEN=xxx
FACEBOOK_APP_SECRET=xxx

# Push Notifications (Firebase)
FIREBASE_PROJECT_ID=xxx
FIREBASE_PRIVATE_KEY=xxx
FIREBASE_CLIENT_EMAIL=xxx

# AWS
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=xxx
AWS_SECRET_ACCESS_KEY=xxx
AWS_S3_BUCKET=ticktime-media

# Queue
SQS_QUEUE_URL=https://sqs.us-east-1.amazonaws.com/xxx/messages

# Monitoring
SENTRY_DSN=xxx
DATADOG_API_KEY=xxx

# Feature Flags
ENABLE_AB_TESTING=true
ENABLE_AI_OPTIMIZATION=true
```

---

## Security Architecture

### Authentication Flow

```
1. User submits credentials
2. Server validates credentials
3. Server generates JWT with user claims
4. JWT returned to client
5. Client stores JWT in httpOnly cookie
6. Client sends JWT with each request
7. Server validates JWT and authorizes request
```

### Authorization (RBAC)

```typescript
enum Permission {
  // Campaigns
  CAMPAIGN_VIEW = 'campaign:view',
  CAMPAIGN_CREATE = 'campaign:create',
  CAMPAIGN_EDIT = 'campaign:edit',
  CAMPAIGN_DELETE = 'campaign:delete',
  CAMPAIGN_SEND = 'campaign:send',
  
  // Contacts
  CONTACT_VIEW = 'contact:view',
  CONTACT_EDIT = 'contact:edit',
  CONTACT_DELETE = 'contact:delete',
  CONTACT_IMPORT = 'contact:import',
  
  // Analytics
  ANALYTICS_VIEW = 'analytics:view',
  ANALYTICS_EXPORT = 'analytics:export',
  
  // Admin
  USER_MANAGE = 'user:manage',
  SETTINGS_EDIT = 'settings:edit',
}

const rolePermissions = {
  ADMIN: [/* all permissions */],
  USER: [
    Permission.CAMPAIGN_VIEW,
    Permission.CAMPAIGN_CREATE,
    Permission.CAMPAIGN_EDIT,
    Permission.CONTACT_VIEW,
    Permission.ANALYTICS_VIEW,
  ],
  VIEWER: [
    Permission.CAMPAIGN_VIEW,
    Permission.CONTACT_VIEW,
    Permission.ANALYTICS_VIEW,
  ],
};
```

### Data Encryption

- **In Transit:** TLS 1.3
- **At Rest:** AES-256 encryption for database and S3
- **API Keys:** Hashed with bcrypt before storage
- **Sensitive Fields:** Encrypted at application layer

### Security Best Practices

1. **Input Validation:** Zod schemas for all inputs
2. **SQL Injection:** Prisma ORM with parameterized queries
3. **XSS Protection:** React auto-escaping + CSP headers
4. **CSRF Protection:** SameSite cookies + CSRF tokens
5. **Rate Limiting:** Express rate limit middleware
6. **Dependency Scanning:** Snyk / Dependabot
7. **Security Headers:** Helmet.js

---

## Monitoring & Observability

### Logging Strategy

```typescript
// lib/utils/logger.ts

import winston from 'winston';

export const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.json()
  ),
  defaultMeta: { service: 'ticktime-communications' },
  transports: [
    new winston.transports.Console(),
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' }),
  ],
});

// Usage
logger.info('Campaign created', {
  campaignId: campaign.id,
  userId: user.id,
  channels: campaign.channels,
});

logger.error('Message send failed', {
  messageId: message.id,
  error: error.message,
  stack: error.stack,
});
```

### Metrics to Track

```typescript
// Application Metrics
- Request rate (req/sec)
- Response time (p50, p95, p99)
- Error rate (%)
- Active users

// Campaign Metrics
- Messages sent per hour
- Delivery rate by channel
- Open rate by campaign
- Click-through rate

// Infrastructure Metrics
- CPU utilization
- Memory usage
- Database connections
- Queue depth
- API rate limits remaining
```

### Alerting Rules

```yaml
# Example alert configuration

alerts:
  - name: High Error Rate
    condition: error_rate > 5%
    duration: 5m
    severity: critical
    
  - name: Slow Response Time
    condition: p95_response_time > 2s
    duration: 10m
    severity: warning
    
  - name: Low Delivery Rate
    condition: delivery_rate < 95%
    duration: 15m
    severity: warning
    
  - name: Queue Backlog
    condition: queue_depth > 10000
    duration: 5m
    severity: warning
```

---

## Development Workflow

### Local Development Setup

```bash
# 1. Clone repository
git clone https://github.com/ticktime/communications-platform.git
cd communications-platform

# 2. Install dependencies
npm install

# 3. Set up environment
cp .env.example .env.local
# Edit .env.local with your credentials

# 4. Start database (Docker)
docker-compose up -d postgres redis

# 5. Run migrations
npx prisma migrate dev

# 6. Seed database
npx prisma db seed

# 7. Start development server
npm run dev

# 8. Open browser
# http://localhost:3000
```

### Git Workflow

```
main (production)
  │
  ├── develop (staging)
  │     │
  │     ├── feature/campaign-builder
  │     ├── feature/whatsapp-integration
  │     └── bugfix/email-tracking
  │
  └── hotfix/critical-bug
```

### Testing Strategy

```typescript
// Unit Tests (Jest)
npm run test

// Integration Tests
npm run test:integration

// E2E Tests (Playwright)
npm run test:e2e

// Test Coverage
npm run test:coverage
```

### CI/CD Pipeline

```yaml
# .github/workflows/ci.yml

name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run lint
      - run: npm run type-check
      - run: npm run test
      - run: npm run test:e2e

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npm run build
      
  deploy:
    needs: build
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to Production
        run: |
          # Deploy to Vercel/AWS
          npm run deploy
```

---

## Document Control

**Version History:**

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-02-04 | Tech Team | Initial architecture draft |

**Next Steps:**
1. Technical architecture review
2. Infrastructure provisioning
3. Development environment setup
4. Begin implementation (Sprint 1)

---

*End of Technical Architecture Document*
