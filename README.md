# Buy Unraid License Key: Starter vs Unleashed vs Lifetime, What the 6-Device Limit Really Counts, and What You Pay After Year One (Full Price, Upgrade and Transfer Table)

Unraid sells three one-time licences: **Starter at $49**, **Unleashed at $109** and **Lifetime at $249**. One key per server, no subscription, nothing auto-renews. Buy Starter if your build tops out at one parity drive, four data drives and a single cache SSD. Buy Unleashed the moment a seventh storage device enters the plan, or a mirrored cache pool does. Lifetime only makes financial sense if you would pay the $36 annual update fee for about five years anyway.

Every number below comes from Unraid's own price list and licensing documentation, checked against the live pages rather than from memory.

> **Quick pick:** Starter (**$49**) for six storage devices or fewer, parity included. Unleashed (**$109**) if you need a seventh device, expect to grow, or want a 20-plus drive array. Lifetime (**$249**) if the server will stay in service long enough that yearly update fees pass $249. 👉 [Compare the three tiers and current prices](https://unraid.net/pricing?via=a68991)

## All Unraid licence tiers, side by side

| Licence | Price (one-time) | Array drives (incl. parity) | Total attached storage | Included updates | Buy |
| --- | --- | --- | --- | --- | --- |
| Starter | **$49** | Up to 6 | 6 devices | 1 year, then $36/yr optional | [Buy Starter for $49](https://unraid.net/pricing?via=a68991) |
| Unleashed | **$109** | Up to 30 (28 data + 2 parity) | Unlimited* | 1 year, then $36/yr optional | [Buy Unleashed for $109](https://unraid.net/pricing?via=a68991) |
| Lifetime | **$249** | Up to 30 (28 data + 2 parity) | Unlimited* | Lifetime of the product | [Buy Lifetime for $249](https://unraid.net/pricing?via=a68991) |

\* "Unlimited" means the licence imposes no cap; the hardware and the OS do. The array itself still stops at 30 drives.

Pools are where Starter and the other two tiers separate further:

| Licence | Named pools | Devices per pool | Annual update fee |
| --- | --- | --- | --- |
| Starter | Up to 6 | Up to 6 | $36 (optional) |
| Unleashed | Up to 34 | Up to 200 | $36 (optional) |
| Lifetime | Up to 34 | Up to 200 | None |

All three tiers ship the identical feature set: parity-protected array, ZFS/BTRFS/XFS pools, Docker containers, VMs, Community Applications, VPN and Tailscale remote access. Nothing is held back for a higher tier. The only differences are device counts and how long updates last.

## What you actually get when you buy a key

You get a licence file (`.key`) bound to your server's boot device, not a serial number you type into a box. Unraid identifies the server by the GUID of the USB flash drive, or by a TPM on 7.3 and later with internal boot configured.

Installation takes one of three routes, all of them short:

1. **From the web interface.** Copy the key URL from the account portal, open *Tools → Registration*, paste it into *Key file URL* and click *Install*.
2. **Over the network.** Drop the `.key` file into the `config` folder of the `flash` share, then stop and start the array.
3. **On the USB drive itself.** Shut the server down, put the boot drive in another computer, copy the `.key` into `/config`, and make sure it is the only `.key` file there before rebooting.

Buying an activation code instead of activating straight from the server works too. Codes never expire before redemption, which makes them the sensible option if the hardware has not arrived yet or the licence is a gift. Redeem the code from the account menu in the top-right of the web interface, and the key file arrives by email.

## The six-device limit on Starter, counted the way Unraid counts it

"Devices" means every storage device present before the array starts, with two exceptions: one eMMC device and one USB device are not counted. Your boot flash therefore does not consume a slot. Parity drives do.

A typical Starter build looks like this: one parity drive, four data drives, one cache SSD. That is exactly six. Add a second SSD to mirror the cache pool and you are at seven, which means Unleashed. Same if you want a fifth data drive. People usually discover this while planning redundancy, not while planning capacity, so decide on a mirrored cache before checkout rather than after.

The gap is $60 at purchase ($49 versus $109). 👉 [Buy Starter at $49 if six devices is genuinely your ceiling](https://unraid.net/pricing?via=a68991)

## "Unlimited" stops at 30 array drives

Unleashed and Lifetime remove the licence cap on attached devices but leave the OS limits in place: a maximum of 30 drives in the parity-protected array, 28 of them data plus two parity, with up to 34 named pools holding up to 200 devices each. Extra disks beyond the array can go to pools, VMs or unassigned devices.

For most home servers this ceiling never appears. It matters if you are planning a 30-bay chassis and assuming a bigger licence unlocks a bigger array. It does not. Dual parity also consumes two of the 30 slots, which is worth remembering when you price out a 28-data-drive build.

## Buying Starter first costs $9 more, every time

Unraid lets you upgrade without repurchasing, and the upgrade fees are published:

| Upgrade | Fee | Total spent versus buying direct |
| --- | --- | --- |
| Starter → Unleashed | $69 | $49 + $69 = **$118** (vs $109) |
| Starter → Lifetime | $209 | $49 + $209 = **$258** (vs $249) |
| Unleashed → Lifetime | $149 | $109 + $149 = **$258** (vs $249) |

The pattern is consistent: starting small and moving up costs $9 more than choosing the final tier on day one. That is a cheap option to keep, not a penalty. If you are genuinely unsure whether you will pass six devices, buy Starter, run it for a year, and pay the $9 later.

If you are already fairly sure you want unlimited devices, skip the two-step. 👉 [Buy Unleashed at $109 and avoid the $69 upgrade later](https://unraid.net/pricing?via=a68991)

## The $36 update fee, and where Lifetime breaks even

Starter and Unleashed include one year of updates. After that, $36 a year keeps new feature releases coming. Stop paying and the licence still works: you keep running your current version, and you can still install patch releases within the same minor version while that version remains supported. Unraid supports the two most recent public minor releases, so once your version drops off that list you stop receiving security fixes until you extend.

Here is what five years costs if you extend every year:

| Licence | Year 1 | Years 2–5 in fees | Five-year total |
| --- | --- | --- | --- |
| Starter | $49 | $144 | **$193** |
| Unleashed | $109 | $144 | **$253** |
| Lifetime | $249 | $0 | **$249** |

Unleashed plus four years of updates lands $4 above Lifetime's one-time price. Past year five it keeps climbing. Lifetime and Starter never cross within a realistic lifespan: Starter with six years of extensions totals $229 against $249, and it takes about seven years before Starter with continuous updates becomes the more expensive choice.

You can also skip years and pay later to get back onto a supported release, so the $36 is a per-year purchase rather than a rolling commitment.

One knock-on effect of skipping: if you let a licence lapse and your minor version reaches end of life, you cannot install newer patches until you extend. Budget the $36 for servers exposed to the internet.

## Trial, refunds, and what happens when the boot drive dies

The trial runs 30 days with full functionality and no storage device limit. It needs an internet connection at boot for the initial validation, and it can be extended twice by 15 days each, so 60 days total is available if you request both extensions from *Tools → Registration*.

**All sales are final.** Unraid's licensing documentation states plainly that licences and activation codes are non-refundable, used or unused. The 30-day trial exists so you can confirm hardware compatibility and the interface before money changes hands. Use it. 👉 [Start with the trial, then buy the tier you land on](https://unraid.net/pricing?via=a68991)

If the boot device fails, you do not buy again. Install Unraid on a new flash drive, boot it, open *Tools → Registration* and click *Replace Key*. The first transfer goes through automatically at any time; after that the automated system allows one transfer every 12 months, and anything more frequent goes through support with both GUIDs. Back the boot drive up, because recovery is much calmer with a copy in hand.

The trial licence is the exception: it is locked to the original boot device and cannot be moved.

## Are there Unraid coupon codes?

Not right now. Unraid's official price list shows the standard $49 / $109 / $249, and no public discount code appears on it. The company does run periodic promotions — a Cyber Weekend sale in late November 2026 took 20% off Starter and 25% off Unleashed, and ended before this was written. Coupon aggregator sites advertising "45% off" codes are listing offers Unraid does not publish, and there is no way to verify them before checkout.

If timing is flexible and you want the sale price, waiting for the next official promotion is the only reliable route. If you need the server running now, the one-time prices above are the whole cost, and the only recurring charge is the optional $36.

## Already holding a Basic, Plus or Pro key?

Those three tiers are legacy: no longer sold, but still valid with lifetime updates, and still upgradeable. Basic covers 6 attached devices, Plus covers 12, Pro has no licence cap.

| Legacy upgrade | Fee |
| --- | --- |
| Basic → Unleashed | $49 |
| Plus → Unleashed | $19 |
| Basic → Plus | $89 |
| Basic → Pro | $139 |
| Plus → Pro | $109 |

Legacy holders pay less to reach unlimited devices than a new Starter customer does: $19 from Plus, $49 from Basic, against $69 from Starter. If you are sitting on an old Plus key and hitting the 12-device wall, that $19 is the cheapest upgrade Unraid sells.

## Questions that come up before checkout

**Can one key run two servers?** No. Licences are issued per server, and each server needs its own boot device and its own key.

**Can I resell a key I no longer use?** The licence grant is non-transferable and support does not cover keys moved to a third party, so a second-hand key bought on a forum is a risk, not a saving.

**Does swapping motherboards or drives require a new licence?** No. Only the boot device identity matters, and that is handled by the key replacement process.

**Is there a student, team or enterprise tier?** The official price list has three tiers, all single-server. There is no multi-seat or organisational licence on it.

## Which one to buy

Work backwards from the build, not from the price:

- **Six storage devices or fewer, permanently:** Starter at $49. Four data drives, one parity, one cache SSD is the shape of that build.
- **A seventh device, a mirrored cache, or any plan to grow:** Unleashed at $109. Paying $60 more now beats a $69 upgrade plus $9 in friction.
- **A 20 to 30 drive array:** Unleashed or Lifetime, since the array caps at 30 drives either way and the licence stops being the constraint.
- **A server you intend to keep for five years or more:** Lifetime at $249, which is roughly what Unleashed plus four years of update fees costs.
- **Not yet convinced the OS suits you:** run the 30-day trial first. Nothing is refundable afterwards.

Two things to confirm before paying: that your planned device count includes parity and any cache drives, and that you have a backup of the boot flash once the key is installed.

👉 [Buy an Unraid licence key at the current official price](https://account.unraid.net/buy?via=a68991)
