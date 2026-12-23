---
title: "IM Service Type Registry for vCard"
abbrev: "vCard IM Service Types"
category: std
ipr: trust200902
submissiontype: IETF
docname: draft-kisst-calext-im-service-type-00
date: 2026-12-23
area: ART
workgroup: calext
keyword:
  - vCard
  - instant messaging
  - IMPP
  - SERVICE-TYPE

author:
  - fullname: KissT
    country: CH

normative:
  RFC6350:
  RFC8126:
  RFC9554:

informative:

--- abstract

This document defines an IANA registry for Instant Messaging (IM)
service type tokens for use with the vCard IMPP property and its
SERVICE-TYPE parameter.  The registry provides a canonical,
deduplicated set of identifiers for instant messaging services and
protocols, enabling interoperable exchange of IM contact details
in vCard objects.  An initial set of 178 service type values is
registered, five of them deprecated.

--- middle

# Introduction

The vCard format {{RFC6350}} defines the IMPP property for
representing instant messaging and presence protocol contact
information.  {{RFC9554}} introduced the SERVICE-TYPE parameter,
which may be applied to both IMPP and SOCIALPROFILE properties to
name the online service associated with a contact address.

However, no registry exists to govern the values used with
SERVICE-TYPE when applied to instant messaging services.  In
practice, implementations have invented their own ad-hoc
identifiers, leading to inconsistency, duplication, and
interoperability failures.  For example, one application may use
"WhatsApp" while another uses "whatsapp" or "wa" for the same
service.

This document establishes an IANA registry of IM service type
tokens.  Each token is a short, lowercase, ASCII string that
uniquely identifies an instant messaging service or protocol.
The registry provides:

- A canonical identifier for each IM service
- A reference URL for the service or its defining specification
- A suggested URI format for addressing contacts on that service
- Registration policies that allow the registry to grow as new
  services emerge

## Requirements Language

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY",
and "OPTIONAL" in this document are to be interpreted as described
in BCP 14 {{!RFC2119}} {{!RFC8174}} when, and only when, they
appear in all capitals, as shown here.

# Conventions

## Token Format

IM service type tokens registered in the registry defined by this
document MUST conform to the following ABNF {{!RFC5234}}:

~~~
im-service-type = 1*( ALPHA / DIGIT )
~~~

Tokens MUST consist solely of lowercase ASCII letters (a-z) and
digits (0-9).  Tokens MUST NOT contain hyphens, underscores,
spaces, or other punctuation.  This constraint ensures tokens are
unambiguous, easy to compare, and safe for use in URIs and
structured data formats.

Implementations that create a SERVICE-TYPE value from this registry
MUST use the registered lowercase form.  Values MUST be compared
case-insensitively when looking them up in the registry.  Because
{{Section 4.9 of RFC9554}} defines the parameter value as
case-sensitive, implementations MUST preserve the letter case of
values received from other parties, even when a value matches a
registered token.

## Usage with IMPP

When the SERVICE-TYPE parameter is used on an IMPP property, its
value SHOULD be a token from the IM Service Type Registry defined
in this document.

The IMPP property value SHOULD be a URI that can be used to
initiate communication via the identified service.  Where no
standard URI scheme exists for a service, an HTTPS URL to the
user's profile or a service-specific deep link MAY be used.

Examples:

~~~
IMPP;SERVICE-TYPE=xmpp:xmpp:alice@example.com
IMPP;SERVICE-TYPE=signal:https://signal.me/#p/+15551234567
IMPP;SERVICE-TYPE=matrix:matrix:u/alice:example.com
IMPP;SERVICE-TYPE=telegram:https://t.me/alice
IMPP;SERVICE-TYPE=discord:https://discord.com/users/123456789
IMPP;SERVICE-TYPE=irc:irc://irc.libera.chat/alice
IMPP;SERVICE-TYPE=simplex:https://simplex.chat/contact#...
IMPP;SERVICE-TYPE=threema:https://threema.id/ABCD1234
IMPP;SERVICE-TYPE=whatsapp:https://wa.me/15551234567
IMPP;SERVICE-TYPE=sip:sip:alice@example.com
~~~

# Service Categories

While the registry itself is a flat list, implementations may
find it useful to understand the general categories of services
represented.  These categories are informational and are not
part of the registry data:

- **Open protocols**: Services based on open, standardized
  protocols (e.g., xmpp, matrix, sip, irc, activitypub)

- **Commercial platforms**: Proprietary messaging services
  (e.g., whatsapp, signal, telegram, discord, slack)

- **Mesh/offline-capable**: Services designed for
  communication without internet infrastructure
  (e.g., meshtastic, briar, bridgefy)

- **Enterprise**: Workplace collaboration platforms
  (e.g., microsoftteams, slack, mattermost, rocketchat)

# Security Considerations

## Privacy

The presence of IMPP properties with SERVICE-TYPE parameters in
a vCard reveals which messaging services a contact uses.  This
metadata may be sensitive, as it can indicate security practices,
political affiliations, or geographic location.  Implementations
SHOULD treat IM service type information with the same privacy
considerations as other contact details.

## Enumeration

A vCard containing multiple IMPP entries with different
SERVICE-TYPE values effectively provides a messaging service
fingerprint of the contact.  Parties handling such vCards SHOULD
be aware that this information could be used for profiling or
correlation across services.

## Service Verification

The registration of a service type token in this registry does
not constitute an endorsement of the service's security
properties.  Implementations MUST NOT infer security guarantees
(such as end-to-end encryption) from the presence of a
SERVICE-TYPE token alone.

## URI Scheme Trust

When no standard URI scheme exists for a service, HTTPS URLs or
service-specific deep links are used as IMPP values.
Implementations MUST validate and sanitize such URIs before use
to prevent injection attacks or unintended navigation.

# IANA Considerations

## IM Service Type Registry

IANA is requested to create a new registry titled "vCard IM
Service Type Tokens" within the "vCard Elements" registry group.

### Registration Policy

New registrations in this registry are subject to Expert Review
{{RFC8126}}.  The designated expert(s) SHOULD verify that:

1. The token conforms to the format defined in Section 2.1.
2. The service or protocol is a real, operational instant
   messaging system or protocol with text-based messaging as
   a primary feature.
3. The entry represents a service or protocol, not a client
   application that connects to another protocol.
4. The token does not duplicate an existing entry (including
   equivalent services under different names).
5. The reference URL points to a legitimate, publicly accessible
   resource describing the service or protocol.
6. Defunct or abandoned services SHOULD be marked as deprecated
   rather than removed, to prevent token reuse.

### Registry Template

Each entry in the registry contains the following fields:

- **Token**: The service type identifier (lowercase ASCII)
- **Name**: Human-readable name of the service
- **Reference URL**: URL to the service or its specification
- **Suggested URI**: Example URI format for addressing users
- **Status**: "active" or "deprecated"
- **Change Controller**: Entity authorized to update the entry

### Initial Registry Contents

The following table contains the initial set of IM service type
tokens with Status "active".

| Token | Reference URL | Suggested URI |
|-------|---------------|---------------|
| 2go | https://www.2go.im | (phone-number-based) |
| activitypub | https://www.w3.org/TR/activitypub/ | https://instance/@user |
| adamantmessenger | https://adamant.im | https://msg.adamant.im/?address=U... |
| aitu | https://aitu.io | (phone-number-based) |
| arattai | https://www.arattai.in | (phone-number-based) |
| armortext | https://armortext.com | (instance-specific) |
| bale | https://bale.ai | https://ble.ir/username |
| balsio | https://www.balsio.com | (email-address-based) |
| bbmenterprise | https://www.blackberry.com/us/en/support/enterprise-apps/bbm-enterprise | (app-based) |
| bchat | https://bchat.beldex.io | (app-based) |
| berty | https://berty.tech | https://berty.tech/id#contact/... |
| bip | https://bip.com | (phone-number-based) |
| bitchat | https://bitchat.free | (peer-identity-based) |
| blockscan | https://chat.blockscan.com | (ethereum-address-based) |
| botim | https://botim.me | (phone-number-based) |
| briar | https://briarproject.org | briar://... |
| bridgefy | https://bridgefy.me | (peer-identity-based) |
| brosix | https://www.brosix.com | (instance-specific) |
| cabal | https://cabal.chat | cabal://key |
| campfire | https://once.com/campfire | (instance-specific) |
| cellcrypt | https://www.cellcrypt.com | (instance-specific) |
| celo | https://www.celohealth.com | (app-based) |
| chanty | https://www.chanty.com | (instance-specific) |
| chatwork | https://go.chatwork.com | https://www.chatwork.com/#!rid... |
| chitchatter | https://chitchatter.im | https://chitchatter.im/public/room-id |
| ciscojabber | https://www.cisco.com/c/en/us/products/unified-communications/jabber/index.html | xmpp:user@domain |
| cliq | https://www.zoho.com/cliq/ | (instance-specific) |
| comera | https://mycomera.com | (phone-number-based) |
| comm | https://comm.app | https://comm.app/invite/... |
| compass | https://getcompass.com | (instance-specific) |
| coolapp | https://coolapp.com.kh | https://me.coolapp.chat/#acc/id |
| cwtch | https://docs.cwtch.im | (tor-onion-based) |
| databag | https://github.com/balzack/databag | (instance-specific) |
| daze | https://daze.chat | (app-based) |
| deltachat | https://delta.chat | https://i.delta.chat/#... |
| didcomm | https://didcomm.org | did:method:identifier |
| dingtalk | https://www.dingtalk.com | dingtalk://dingtalkclient/action/sendmsg?dingtalk_id=id |
| direct4b | https://direct4b.com/ja/ | (instance-specific) |
| discord | https://discord.com | https://discord.com/users/id |
| doctolibconnect | https://connect.doctolib.com | (app-based) |
| dust | https://usedust.com | (app-based) |
| eitaa | https://eitaa.com | https://eitaa.com/username |
| elgana | https://business.ntt-west.co.jp/service/assist/elgana/ | (instance-specific) |
| elyments | https://www.elyments.com | (app-based) |
| express | https://express.ms | (instance-specific) |
| facebookmessenger | https://www.meta.com/messenger/ | https://m.me/username |
| feishu | https://www.feishu.cn | https://applink.feishu.cn/client/chat/open?openId=id |
| fleep | https://fleep.io | (instance-specific) |
| flock | https://www.flock.com | (instance-specific) |
| fluxer | https://fluxer.com | (instance-specific) |
| gadugadu | https://gg.pl | gg:user_id |
| gap | https://gap.im | https://gap.im/username |
| garminmessenger | https://www.garmin.com/en-US/p/893837/ | (device-paired) |
| gemspace | https://gemspace.com | (app-based) |
| germdm | https://www.germnetwork.com | (app-based) |
| ginlo | https://www.ginlo.net | (app-based) |
| gochat | https://www.gochatapp.net/en/index.jsp | (phone-number-based) |
| googlechat | https://workspace.google.com/products/chat/ | https://chat.google.com/dm/id |
| groupme | https://groupme.com | (app-based) |
| icechat | https://www.ice.com/technology/instant-message | (instance-specific) |
| igap | https://igap.net/ | https://igap.net/username |
| imessage | https://support.apple.com/messages | imessage:phone-or-email |
| imo | https://imo.im/ | (phone-number-based) |
| incircle | https://www.bluetec.co.jp/incircle/ | (instance-specific) |
| instantbloomberg | https://professional.bloomberg.com/products/bloomberg-terminal/collaboration-tools/instant-bloomberg | (instance-specific) |
| irc | https://datatracker.ietf.org/doc/html/rfc1459 | irc://server/channel or ircs:// |
| jami | https://jami.net/ | jami:username-or-hash |
| jandi | https://www.jandi.com | (instance-specific) |
| jiochat | https://www.jio.com/apps/jiochat/ | (phone-number-based) |
| juiker | https://www.juiker.tw | (app-based) |
| kakaotalk | https://www.kakaocorp.com/page/service/service/kakaotalk | https://open.kakao.com/o/id |
| kakaowork | https://www.kakaowork.com | (instance-specific) |
| katzenpost | https://katzenpost.network/ | (protocol-specific) |
| keet | https://keet.io/ | https://keet.io/chat#... |
| keybase | https://keybase.io/ | https://keybase.io/username |
| kik | https://www.kik.com/ | https://kik.me/username |
| kinzoo | https://www.kinzoo.com | (app-based) |
| lark | https://www.larksuite.com/ | https://applink.larksuite.com/client/chat/open?openId=id |
| line | https://line.me/en/ | https://line.me/R/ti/p/line-id |
| lineworks | https://line-works.com | (instance-specific) |
| lotuschat | https://lotuschat.vn | (phone-number-based) |
| lxmf | https://github.com/markqvist/LXMF | (destination-hash-based) |
| matrix | https://matrix.org/ | matrix:u/user:server |
| mattermost | https://mattermost.com/ | mattermost://instance/team/messages/@username |
| max | https://max.ru | https://max.ru/u/profile-hash |
| meshcore | https://meshcore.io | meshcore://contact/add?name=name&public_key=key&type=1 |
| meshtastic | https://meshtastic.org/ | (node-id-based) |
| michat | https://www.michat.sg | (app-based) |
| microsoftteams | https://www.microsoft.com/microsoft-teams/ | https://teams.microsoft.com/l/chat/0/0?users=email |
| mixin | https://messenger.mixin.one/ | mixin://users/id |
| moyaapp | https://moya.app/ | (phone-number-based) |
| mplusmessenger | https://www.mplusapp.com | (phone-number-based) |
| mychat | https://nsoft-s.com/en/ | (instance-specific) |
| nateon | https://nateonweb.nate.com | (app-based) |
| nerimity | https://nerimity.com | https://nerimity.com/app/profile/user-id |
| netsfere | https://www.netsfere.com | (instance-specific) |
| nextcloudtalk | https://nextcloud.com/talk/ | https://instance/call/token |
| nostr | https://nostr.com/ | nostr:npub... |
| olvid | https://olvid.io/ | https://invitation.olvid.io/#... |
| openchat | https://oc.app | https://oc.app/user/user-id |
| oriz | https://oriz.tj | (phone-number-based) |
| osmium | https://osmium.chat | https://osm.pm/i/invite-id |
| outputmessenger | https://www.outputmessenger.com | (instance-specific) |
| pachca | https://pachca.com | (instance-specific) |
| potatochat | https://www.potato.im/ | (app-based) |
| pronto | https://pronto.io/ | (instance-specific) |
| pryvate | https://pryvatemessenger.com | (app-based) |
| pumble | https://pumble.com/ | (instance-specific) |
| qaul | https://qaul.net/ | (peer-identity-based) |
| qq | https://im.qq.com/ | tencent://message/?uin=number |
| quiet | https://tryquiet.org/ | (invite-code-based) |
| rcs | https://www.gsma.com/solutions-and-impact/technologies/networks/rcs/ | tel:+number |
| realtyme | https://www.realtyme.com | (instance-specific) |
| retroshare | https://retroshare.cc/ | (peer-key-based) |
| ricochetrefresh | https://www.ricochetrefresh.net/ | ricochet:onion-service-id |
| ringcentral | https://www.ringcentral.com/ | https://app.ringcentral.com/chat/chat-id |
| rocketchat | https://rocketchat.com/ | https://instance/direct/username |
| rootapp | https://www.rootapp.com | (app-based) |
| rubika | https://rubika.ir/ | (app-based) |
| ryver | https://ryver.com | (instance-specific) |
| saltim | https://saltcommunications.com | (instance-specific) |
| sametime | https://www.hcl-software.com/sametime | (instance-specific) |
| sandes | https://www.sandes.gov.in | (phone-number-based) |
| session | https://getsession.org/ | (account-id-based) |
| signal | https://signal.org/ | https://signal.me/#p/+number |
| silentcircle | https://www.silentcircle.com | (app-based) |
| simplex | https://simplex.chat | https://simplex.chat/contact#... |
| sip | https://datatracker.ietf.org/doc/html/rfc3261 | sip:user@domain |
| slack | https://slack.com | slack://user?team=team-id&id=user-id |
| snapchat | https://www.snapchat.com | https://www.snapchat.com/add/user |
| soroush | https://soroushplus.com | (app-based) |
| stashcat | https://stashcat.com | (instance-specific) |
| status | https://status.app | https://status.app/u/... |
| stealthtalk | https://stealthtalk.com | (app-based) |
| steamfriends | https://store.steampowered.com/chat | https://steamcommunity.com/id/user |
| stoat | https://stoat.chat/ | (instance-specific) |
| symphony | https://symphony.com | https://open.symphony.com/?startChat=user-id |
| teamplus | https://www.teamplus.tech | (instance-specific) |
| teamwire | https://teamwire.eu | (instance-specific) |
| telegram | https://telegram.org | https://t.me/username |
| teleguard | https://teleguard.com | (app-based) |
| threema | https://threema.com | https://threema.id/XXXXXXXX |
| tigerconnect | https://tigerconnect.com | (instance-specific) |
| tinode | https://tinode.co | tinode:topic/user-id |
| tlon | https://tlon.io | (app-based) |
| tocaro | https://tocaro.im | (instance-specific) |
| todus | https://www.todus.cu | (phone-number-based) |
| tox | https://tox.chat | tox:tox-id |
| trillian | https://trillian.im | (app-based) |
| troopmessenger | https://www.troopmessenger.com | (instance-specific) |
| twinme | https://www.twin.me | (peer-based) |
| utopia | https://u.is/en/ | (app-based) |
| valour | https://valour.gg | (app-based) |
| veilidchat | https://veilid.com/chat/ | (public-key-based) |
| viber | https://www.viber.com | viber://chat?number=+number |
| vkmessenger | https://vk.ru | https://vk.me/id123456 |
| vkteams | https://workspace.vk.ru/messenger/ | (instance-specific) |
| webexmessaging | https://www.webex.com/team-collaboration.html | webexteams://im?email=email |
| wechat | https://www.wechat.com | (app-based) |
| wecom | https://work.weixin.qq.com | (enterprise-specific) |
| welink | https://www.huaweicloud.com/product/welink.html | (instance-specific) |
| whatsapp | https://www.whatsapp.com | https://wa.me/number |
| wickr | https://aws.amazon.com/wickr/ | (enterprise-specific) |
| wire | https://wire.com | wire://user/domain/user-id |
| wowtalk | https://www.wowtalk.jp | (instance-specific) |
| xmpp | https://xmpp.org | xmpp:user@domain |
| xmtp | https://xmtp.org | (protocol-specific) |
| yallachat | https://www.yallachat.com/ | (app-based) |
| zalo | https://zalo.me | https://zalo.me/username |
| zangi | https://zangi.com | (app-based) |
| zenzap | https://www.zenzap.co | (instance-specific) |
| zoommessaging | https://www.zoom.com/en/products/team-chat/ | (instance-specific) |
| zulip | https://zulip.com | https://instance/#narrow/dm/user-id |

The following tokens have Status "deprecated".  They are registered
so that existing vCards remain interpretable and the tokens are not
reused.  New vCards SHOULD NOT use them, and no URI format is
suggested.

| Token | Reference URL | Reason |
|-------|---------------|--------|
| ayoba | https://www.ayoba.me | Being phased out by its operator; withdrawn from app stores in March 2026 |
| confide | https://getconfide.com | No longer maintained |
| guilded | https://www.guilded.gg | Shut down on 2025-12-19 |
| twist | https://twist.com | Closes on 2027-03-01 |
| yandexmessenger | https://yandex.ru/support/messenger/ | Merged into Yandex Telemost in September 2026 |

--- back

# Acknowledgements

The initial service list was compiled as a community effort to
create a comprehensive, deduplicated inventory of instant
messaging services and protocols.

# Change Log

## draft-kisst-calext-im-service-type-00

- Initial version
- Validated all entries: removed clients, defunct services,
  non-IM platforms, and hardware devices
- Added suggested URI formats for each service
- Revalidated all entries in December 2026: added missing services,
  deprecated closed ones, removed clients and duplicates, and
  corrected reference URLs and suggested URIs
- Aligned the letter case rules with RFC 9554
