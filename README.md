# vast.ai rent gpu: What Does an Hour Actually Cost, Is the Cheapest Offer Safe, and How Do You Pick a Card? (Live Listing Snapshot + Provider Comparison)

Vast.ai is a marketplace. Hosts list their own machines, Vast does not own or manage the hardware, and every listing carries its own hourly rate, so the same card can cost wildly different amounts depending on which host you pick. In a console snapshot taken for this article, one RTX 5090 sat at **$0.568/hr** on a verified host in Vietnam while another was **$1.192/hr** in a Hungarian datacenter, a 2x RTX 4090 listed at **$1.215/hr**, and a single H200 was **$4.610/hr**. All of those are quoted "plus bandwidth."

What follows is what those numbers actually include, which listings are safe to put production traffic on, where the cheap offers fall apart, and how the rates line up with the published per-GPU prices at RunPod, Lambda and CoreWeave.

> **Quick pick**
> - **Fine-tuning a small model or serving one endpoint:** a Verified RTX 4090 or RTX 5090, roughly $0.57–$1.22/hr for the instance.
> - **Cheapest CUDA box for experiments:** RTX 5060 Ti or RTX 5070, $0.082–$0.165/hr.
> - **Anything customer-facing or audited:** Secure Cloud (Datacenter) listings only, from about $1.19/hr for a 5090.
> - **Large-model training:** H200 at $4.610/hr and up; a 4x B200 instance listed at $32.521/hr.
>
> 👉 [See what the same cards cost on Vast.ai right now](https://cloud.vast.ai/create/?ref_id=893641)

## Vast.ai has no plans, only machine tiers and live offers

There is no Starter, Pro or Business tier here, and nothing is billed monthly. You rent one specific machine from one specific host for an hourly rate, and that rate can move from one day to the next as supply and demand shift across the marketplace. Vast's own guide lists the drivers as GPU model, marketplace supply and demand, and whether you take an on-demand or interruptible instance. The interruptible option is cheaper because the instance can be reclaimed, so it only suits jobs that checkpoint.

The table below is the closest thing to a plan list: representative listings from the console snapshot, grouped by machine tier. Treat the prices as an observed listing, not as official pricing.

| Machine tier and example listing | Card and memory | Listed price (whole instance, plus bandwidth) | What to know | Rent |
| --- | --- | --- | --- | --- |
| Verified, 1x RTX 5060 Ti | 5060 Ti | **$0.082/hr** | Cheapest way onto a CUDA box; fine for small experiments | [Rent an RTX 5060 Ti](https://cloud.vast.ai/create/?ref_id=893641) |
| Verified, 1x RTX 5090, Vietnam | 32GB GDDR7, 1.79 TB/s | **$0.568/hr** | 99.39% reliability, but Max Duration capped at 10 days | [Rent an RTX 5090](https://cloud.vast.ai/create/?ref_id=893641) |
| Secure Cloud, 1x RTX 5090, Hungary | 32GB GDDR7 | **$1.192/hr** | Datacenter tier, the one to use for production | [Rent a Secure Cloud 5090](https://cloud.vast.ai/create/?ref_id=893641) |
| Verified, 2x RTX 4090 | 24GB each | **$1.215/hr** | About $0.61 per card per hour | [Rent a multi-GPU 4090 box](https://cloud.vast.ai/create/?ref_id=893641) |
| Verified, 1x RTX PRO 6000, Norway | 96GB GDDR7 | **$1.354/hr** | Verified but not datacenter; Czechia datacenter version is $1.615/hr | [Rent an RTX PRO 6000](https://cloud.vast.ai/create/?ref_id=893641) |
| Verified, 1x H200, Quebec | 140GB HBM3e, 4.8 TB/s | **$4.610/hr** | A 2x H200 listing was $9.215/hr | [Rent an H200](https://cloud.vast.ai/create/?ref_id=893641) |
| Verified, 4x B200 | 179GB per card | **$32.521/hr** | About $8.13 per GPU per hour | [Rent a B200 node](https://cloud.vast.ai/create/?ref_id=893641) |

Beyond renting raw instances, Vast offers Serverless endpoints that provision and scale GPUs automatically, with no additional surcharge for Serverless, plus a Model Library of ready-to-run templates. Those are a different purchase from an hourly rental and are priced through the same marketplace rates.

## What "From" and "Median" mean, and why the same card has five prices

Vast's live pricing card shows two numbers per GPU. **"From"** is the cheapest offer you can rent at that moment. **"Median"** is the typical rate across all current offers for that card. Both refresh hourly, which is why any figure in this article can be stale by the time you read it.

The gap between From and Median is the whole story of renting on a marketplace. An RTX 5090 at $0.568/hr and another at $1.192/hr are both 5090s with 32GB of GDDR7 and the same 1.79 TB/s of bandwidth. The difference is the host, its location, whether it sits in a certified datacenter, and how long a contract it will accept.

If you want the live number for a specific card rather than a snapshot, 👉 [check the current per-hour listings here](https://cloud.vast.ai/create/?ref_id=893641) and read the price column against the tier badge.

## The real hourly rate is GPU plus storage plus bandwidth

Vast's pricing guide is explicit that total rental cost covers compute, storage and data transfer. The price on a listing card is the GPU rental price plus the hourly cost of the storage you allocated; hover over it and you get the breakdown, including the bandwidth rate.

Three details decide whether your actual bill matches the number you clicked:

- **Disk size is fixed at creation.** The default is 10GB and you set it with a slider before renting. Once the instance exists you cannot change it, so estimate your dataset and checkpoint footprint first.
- **Stopped instances still pay for disk.** Hosts charge for the allocated storage even while the instance is stopped. It is a running meter until you destroy the instance.
- **Bandwidth is separate.** Nearly every console listing reads "$X/hr plus bandwidth." Downloading a few hundred gigabytes of model weights or pushing large datasets out is not free, and the per-TB rate varies by host.

One more thing that trips up comparison shopping: **the listed price is for the whole instance, not per GPU.** The 1x H200 at $4.610/hr and the 2x H200 at $9.215/hr prove it, and the 4x B200 at $32.521/hr works out to roughly $8.13 per card. RunPod, Lambda and CoreWeave all quote per GPU. Put a $32.521/hr Vast listing next to RunPod's $5.89/GPU/hr B200 rate without dividing by four and you will conclude Vast is six times more expensive, which is wrong.

## Is the cheap listing safe to use?

Sometimes. Three columns on the offer card tell you more than the price does.

**Machine tier.** Unverified machines are new hosts that Vast's team has not tested, and they are filtered out of search results by default. Verified machines have passed internal tests. Secure Cloud (Datacenter) machines are verified and confirmed to sit in a datacenter rated TIER 2/3 or certified to ISO 27001; those cards carry a blue label and Vast recommends them for production. If a listing looks suspiciously cheap, check which tier it belongs to before anything else.

**Reliability score.** This tracks historical uptime and health, and every machine starts at 60%. Console listings in the snapshot ranged from 96.0% to 99.89%. A 96% machine is offline roughly an hour a day on average, which is fine for a batch job you can restart and bad for an inference endpoint.

**Max Duration.** This is the longest contract the host will accept. Observed values ran from 7 and 10 days up to 6, 9 and 15 months. The $0.568/hr RTX 5090 is a genuinely good rate, but its 10-day cap rules it out for a three-week training run no matter how cheap it is.

Two failure modes are normal on a marketplace and not a sign anything is broken. Clicking RENT and getting "offer is no longer available" means someone else took that slot first, which happens during demand spikes when many people chase the same machine. And a search that fails with "invalid_request 0 is not a valid search op" usually means an invalid entry in the extra filters attached to your current template; resetting the filters clears it.

Loading is not billed. Startup is usually under five minutes, but with a slow network and a large image, pulling the container can take an hour or more.

👉 [Filter for Verified and Secure Cloud machines before you rent](https://cloud.vast.ai/create/?ref_id=893641)

## Which card for which job

Vast's own recommendations map cleanly onto the price snapshot:

| Workload | Vast's recommended cards | What it costs in the snapshot |
| --- | --- | --- |
| LLM inference | L40S, H100, H200 | H200 1x at $4.610/hr |
| Fine-tuning smaller models | RTX 4090, RTX 5090, A100 | 5090 at $0.568/hr, 2x 4090 at $1.215/hr, A100 PCIe 40GB at $0.603/hr |
| Training large models | H100, H200, B200, B300 | 4x B200 at $32.521/hr |
| 3D rendering | RTX PRO 6000, L40S | PRO 6000 96GB at $1.354–$1.615/hr |
| Scientific computing | A100, H100 | A100 PCIe 40GB at $0.603/hr |

The RTX 4090 is now a legacy card by Vast's own description, and it is still the sensible default for fine-tuning and image generation because 24GB of GDDR6X at $0.61 per card per hour is hard to beat. The RTX 5090 doubles the memory bandwidth to 1.79 TB/s for $0.568/hr on the cheapest verified host, which makes it the better buy when your workload is bandwidth-bound rather than capacity-bound.

Vast's guide adds a point worth internalizing: a more expensive card that finishes the job much sooner can produce a lower total bill. Paying $4.610/hr for an H200 instead of $0.568/hr for a 5090 is a bargain if it turns a two-day job into a four-hour one.

## Renting one, and the compatibility trap

The flow is: sign in at the cloud console, pick a template that defines your Docker image and connection method, filter for GPU model and count (plus Secure Cloud, region, system RAM and CPU if you care), set the disk slider, hit Rent, then connect over Jupyter or SSH.

For RTX 50-series and other Blackwell cards, the template matters more than usual. Blackwell GPUs do not carry the same backwards compatibility as earlier generations, so the template and Docker image must be built on CUDA 12.8 and PyTorch 2.7 or newer. Pick a Recommended template with the `[Automatic]` version tag and leave the Docker image alone; swapping it for an incompatible one can cost you 5-series support entirely. If you bring a custom image, build it against CUDA 12.8 yourself.

One error worth knowing in advance: "server_error Something went wrong on the server" often means your template has a null version tag. Setting the Version Tag to "latest" fixes it.

👉 [Start from an [Automatic] template on Vast.ai](https://cloud.vast.ai/create/?ref_id=893641)

## How Vast.ai compares with RunPod, Lambda and CoreWeave

These are published per-GPU rates checked on July 20, 2026. Configurations and billing terms differ between providers, and Vast's own column in this comparison renders live rather than from a fixed list.

| Provider (published per-GPU rate) | H100 SXM | H200 | B200 | B300 |
| --- | --- | --- | --- | --- |
| RunPod (pod rate per GPU) | $2.99/hr | $4.39/hr | $5.89/hr | $7.39/hr |
| Lambda (8-GPU instance, per GPU) | $3.99/hr | Not listed | $6.69/hr | Not listed |
| CoreWeave (8-GPU on-demand, divided by 8) | $6.16/hr | $6.31/hr | $8.60/hr | Contact sales |

Vast's row in that same official table was still showing "Loading…" when captured, so no Vast H100 rate is quoted here. On H200, the nearest like-for-like is the snapshot's 1x H200 at $4.610/hr for the whole instance, against $4.39/GPU/hr at RunPod and $6.31/GPU/hr at CoreWeave. The Vast figure excludes bandwidth and depends on storage allocation, and the host is a marketplace seller rather than the platform itself, so it is not a straight swap. For H100 specifically, check the live listings rather than trusting any fixed number, including this article's.

## The final rule set

**Just want to try a GPU without committing:** take the cheapest Verified consumer card, an RTX 5060 Ti or 5070 in the $0.08–$0.17/hr range, keep disk at the 10GB default, and confirm the Max Duration covers your session.

**Serving a model or fine-tuning something small:** a Verified RTX 4090 or 5090 between $0.57 and $1.22/hr. Move up to Secure Cloud if real users or client data are involved.

**Running a long training job:** H200 or B200, and read Max Duration before the price. A 10-day cap on a three-week run is a wasted afternoon, and a 96% reliability host will cost you more in restarts than you saved.

**Needing compliance or an audited facility:** Secure Cloud only. That means TIER 2/3 or ISO 27001, blue label, and roughly double the consumer-card rate.

Two things to confirm before you click Rent: that Max Duration is longer than your job, and what the disk allocation plus bandwidth will add to the hourly figure. The number on the card is the compute rate, not the bill.

👉 [Open the Vast.ai console and price your card](https://cloud.vast.ai/?ref_id=893641)
