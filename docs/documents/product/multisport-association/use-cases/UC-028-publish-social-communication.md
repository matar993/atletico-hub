# UC-028: Publish social communication

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor Admin("A-001: Association administrator")
actor TeamManager("A-003: User with squad-manager profile")
actor AreaManager("A-008: Sports-area coordinator")
actor Facebook("A-014: Facebook")
actor Instagram("A-015: Instagram")
systemBoundary app["Atletico Hub"]
  PublishSocialCommunication("UC-028: Publish social communication")
  PrepareSocialContent("Prepare social content")
  SuggestPostIdeas("Suggest social post ideas with AI")
  DraftPost("Draft a social post with AI")
  PlanCampaign("Plan a multi-post campaign and publication calendar with AI")
  CheckGuidelines("Check content against association social guidelines with AI")
  ReviewAIContent("Review and approve AI-generated content")
  PublishPost("Publish post through social platform")
end
Admin -- PublishSocialCommunication
Admin -- SuggestPostIdeas
Admin -- DraftPost
Admin -- PlanCampaign
Admin -- ReviewAIContent
TeamManager -- PublishSocialCommunication
TeamManager -- SuggestPostIdeas
TeamManager -- DraftPost
TeamManager -- PlanCampaign
TeamManager -- ReviewAIContent
AreaManager -- PublishSocialCommunication
AreaManager -- SuggestPostIdeas
AreaManager -- DraftPost
AreaManager -- PlanCampaign
AreaManager -- ReviewAIContent
Facebook -- PublishPost
Instagram -- PublishPost
PublishSocialCommunication ..> : include PrepareSocialContent
PublishSocialCommunication ..> : include PublishPost
PublishSocialCommunication ..> : include CheckGuidelines
SuggestPostIdeas ..> : extend PrepareSocialContent
DraftPost ..> : extend PrepareSocialContent
PlanCampaign ..> : extend PrepareSocialContent
ReviewAIContent ..> : extend PublishSocialCommunication
```

> **Status**: The use case and its permission rules are selected. Association administrators may use AI and publish across association social content. Area managers and `squad-manager` users may use AI and publish only within their own scopes, without administrative review. An AI agent checks social guidelines and blocks non-compliant content until it is corrected and passes another check. A human publisher must approve AI-generated content and start publication; AI cannot publish autonomously. Post-link tracking is excluded.

## Goal

Publish association communication through Facebook or Instagram.

## Content types and calendar links

- The app supports association news and institutional notices, event and initiative promotions, sports updates including results and matches, and promotional or awareness campaigns.
- A post or campaign may link to a relevant calendar event; this is optional.

## Actors

- A-001: Association administrator
- A-003: User with the `squad-manager` profile
- A-008: Sports-area coordinator acting as area manager
- A-014: Facebook
- A-015: Instagram

## Permissions and scope

- Association administrators can use AI and publish content for any association scope on the official Facebook and Instagram channels.
- Area managers and `squad-manager` users can use AI and publish only content within their own area or team scope; no administrative review is required.
- A human publisher reviews and approves AI-generated content before publication.
- Non-AI content requires no separate approval; the authorized publisher may publish it after it passes the AI guideline check.
- These permissions use existing profiles; no dedicated social-publishing profile is required.

## Selected flow

1. An authorized user prepares content manually or asks an AI agent to suggest or draft it within their permitted scope.
2. For a campaign, the agent proposes multiple posts and a publication calendar.
3. An AI agent checks the content against association social guidelines; if it is non-compliant, publication is blocked until the content is corrected and passes a new check.
4. A human publisher reviews and approves AI-generated content; non-AI content needs no separate approval.
5. The authorized publisher starts publication through the app, which publishes directly through the selected social platform.
6. The app does not store a link to the published post.

## Open points

- The association's social publishing guidelines and their maintenance are TBD.
