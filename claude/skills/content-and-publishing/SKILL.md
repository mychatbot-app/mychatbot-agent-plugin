---
name: content-and-publishing
description: >-
  Inspect MyChatBot social accounts, analytics, and ads, or publish and
  schedule social posts with media the owner supplies. Use only for explicit
  UGC/content work; never infer publication from a request to prepare a draft.
---

# Publish content and read results

Load `mychatbot-plugin-basics-claude` and its safety reference. Drafting,
approval, and publication are distinct stages.

The plugin does not generate images, video, audio, or speech. Media for a post
is an existing hosted image or video URL that the owner supplies; media
generation stays in the MyChatBot dashboard.

## Inspect

Use content operations from the single MyChatBot connection. Read
`list_accounts`, and only the analytics or ads reports needed, such as `list_ad_accounts`,
`list_campaigns`, `get_campaign_tree`, or `list_ads`. Subscription gates and
current tool schemas are authoritative.
When the user asks for best-time publication, also call
`get_best_times_to_post` before the proposal.

## Draft

Write the post text with the owner and treat it as a draft until approved. When
the post needs an image or video, ask the owner for the hosted URL; do not
invent one or substitute an asset the owner did not name. A request to draft and
publish establishes the goal, but it is not approval to publish.

## Publish or schedule

Resolve the exact connected account with `list_accounts`. Before
`create_post`, show account(s), final text, media, link, publish/schedule time
and timezone, and whether the action is immediate. Obtain a separate publication
approval and call `create_post` once.

Verify with `get_post` and report platform post IDs/status, scheduled time,
partial platform failures, and edits or deletions that the current MCP does not
support. Never automatically retry an ambiguous publication result.
