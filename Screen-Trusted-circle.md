# Trusted circle

The people a new request goes to. Here a user sees who's in their circle,
adds someone by email or phone, changes the nickname they use for someone, or
removes someone.

**Drawn by:** `packages/sdk/src/ui/screens/Circle.tsx` (components `Circle` and `Member`).
**Opened from:** the **Trusted circle** card at the bottom of both the borrower
and the lender home ([FamilyShield hub](Screen-FamilyShield-hub)). A bank can
also open it directly with `initialRoute: { name: 'circle' }`
(see `docs/INTEGRATION.md`). **Back** returns to the home.

## What's on it → where it comes from

| Part | Code | Data |
| --- | --- | --- |
| "In your circle · 3" and one row per member | `circle.map(...)` in `Circle` | `profile.circle` from `GET /me`, i.e. the caller's rows in `circles.csv` |
| Big name ("Mom") and the full name under it ("Grace Chen") | `Member` | `nickname` in `circles.csv`; first and last name in `people.csv`. With no nickname, only the first name shows |
| **Rename** → text box + **Save** | `Member` (`editing`) | `api.renameCircleMember` → `POST /me/circle/:memberId/nickname`. An empty box clears the nickname |
| **Remove** → "Remove Mom from your circle?" + **Keep** / **Remove** | `Member` (`removing`) | `api.removeCircleMember` → `POST /me/circle/:memberId/remove` |
| The sentence under the remove question | `consequence` in `Member` | Worked out from your own loan (`myLoan`); see "What removing someone does" below |
| **Their email or phone**, **Their name**, **What you call them**, **Add to circle** | the add form in `Circle` | `api.addCircleMember` → `POST /me/circle` with `{ contact, name, nickname }`. Matched against `email` / `phone` in `people.csv` (and `new_people.csv`) |
| Yellow "Functional mockup" note | `<DemoHint>` | Demo mode only |
| Red message at the top ("They're already in your circle.") | `Screen` in `kit.tsx` | The back-end's own message. The screen scrolls it into view |

Every change writes your working copy `data/local/circles.csv` and the list
redraws from the server's answer. **Reset functional mockup** (or
`npm run data:reset`) puts the shared circles from `data/circles.csv` back.

## The rules (all checked by the back-end)

The screen doesn't repeat the rules; it shows whatever message the back-end
sends (`addCircleMember`, `renameCircleMember`, `removeCircleMember` in
`packages/service/src/service.ts`):

| Try | Message |
| --- | --- |
| Leave "Their email or phone" empty | Enter their email or phone number. |
| Something that isn't an email or US phone (e.g. `mom`, `555-0102`, `111 111 1111`) | That doesn't look like an email or a US phone number… |
| Your own email or phone | You can't add yourself to your own circle. |
| Someone already in your circle | They're already in your circle. |
| A nickname over 40 characters | Keep nicknames to 40 characters or fewer. |
| A name over 60 characters | Keep names to 60 characters or fewer. |

Emails ignore upper/lower case. Phones must be **US numbers**: 10 digits, with
an area code and exchange that don't start with 0 or 1. Spaces, brackets, dots,
dashes and a leading `+1` are ignored, so `(607) 555-0102`, `607.555.0102` and
`+1 607 555 0102` are the same number. Rules: `packages/service/src/contact.ts`.

## Adding someone new to FamilyShield

If nobody has that email or phone yet, the back-end **creates a FamilyShield
account** for it (`addCircleMemberByContact` in
`packages/service/src/service.ts`) and saves it in your working copy
`data/local/new_people.csv`. It's named after **Their name**, or after the email
(the part before `@`) or the phone number if that's empty. New accounts start
with a $0 balance and appear in **Viewing as**, so you can switch to them.

This is the short-term step. The plan:

1. **Now:** add by email or phone; a missing account is created.
2. **Next:** the new person gets an invitation link to register with FamilyShield.
3. **Later:** they're only added once they verify the bank account behind that
   email or phone.

Adding is one-sided: the other person isn't asked. They only hear from you
when you send a request, and they can always say "Not this time".

## What removing someone does

| Your own loan is… | Removing them… |
| --- | --- |
| None, repaid or cancelled | Only means your next request won't go to them |
| Collecting offers | Their offer is withdrawn; if they hadn't answered, they no longer can |
| Signing or active, with them as a lender | Nothing changes on the loan: the agreement stands and autopay still repays them. Their name still shows on your loan screens (without your nickname) |

This mirrors `withdrawMember` in `packages/core/src/loan.ts`. Removing someone
only changes your circle, never theirs.

## Trying it in the functional mockup

| Person | Email | Phone |
| --- | --- | --- |
| Alex Chen | `alex.chen@example.com` | `(607) 555-0101` |
| Grace Chen (Mom) | `grace.chen@example.com` | `(607) 555-0102` |
| Maya Lin | `maya.lin@example.com` | `(607) 555-0103` |
| Lisa Park | `lisa.park@example.com` | `(607) 555-0104` |

- As **Alex**, everyone else is already in the circle: remove **Aunt Lisa**, then
  add `lisa.park@example.com` back with the nickname "Aunt Lisa".
- Switch **Viewing as** to **Grace Chen** (Mom): Maya isn't in her circle, so
  add `607-555-0103`.
- Add someone new, e.g. `sam.rivera@example.com` with the name "Sam Rivera",
  then find Sam in **Viewing as**.
- **Reset functional mockup** removes the new accounts again.

## Common changes

- **Wording on the screen:** all text is in `Circle.tsx`.
- **Wording of a rule message:** the `FamilyShieldError(...)` lines in the
  circle section of `packages/service/src/service.ts`.
- **The starting circles everyone gets:** `data/circles.csv`, then
  `npm run data:reset`.
- **A demo person's email or phone:** the `email` and `phone` columns of
  `data/people.csv`.
- **How emails and phones are read:** `packages/service/src/contact.ts`.
