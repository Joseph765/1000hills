<script lang="ts">
	import Heading from '#lib/components/Heading.svelte';
	import Text from '#lib/components/Text.svelte';
	import Button from '#lib/components/Button.svelte';
	import HillsDivider from '#lib/components/HillsDivider.svelte';
	import VideoEmbed from '#lib/components/VideoEmbed.svelte';

	const disciples = [
		{
			title: 'A home',
			text: 'The disciples live together at the Disciple House, a home 1000 Hills rents for them.'
		},
		{
			title: 'Work that matters',
			text: 'They run the ministry day to day, setting up and breaking down every service.'
		},
		{
			title: 'A presence in the neighborhood',
			text: 'They care for neighbors nearby, especially single mothers and elderly neighbors who come for food, clothing, and other needs.'
		}
	];

	const happens = [
		{
			title: 'A different church each day',
			text: 'Churches across Houston take turns hosting, so the field is never empty.'
		},
		{
			title: 'A meal to share',
			text: 'A meal is served with a smile and a conversation.'
		},
		{
			title: 'Worship and the Word',
			text: 'Songs, prayer, and a message of hope for anyone who needs it.'
		}
	];
</script>

<svelte:head>
	<title>Church in the Field · 1000 Hills Ministry</title>
	<meta
		name="description"
		content="Bring the hope of Jesus to those living in despair. Every day, we hold church outdoors in Houston to worship, pray, preach the gospel, and share a meal with people facing homelessness, addiction, and poverty."
	/>
</svelte:head>

<section class="hero" aria-labelledby="hero-title">
	<div class="hero-inner">
		<div class="hero-copy">
			<Text variant="eyebrow">Church in the Field</Text>

			<Heading level={1} id="hero-title">Bring the hope of Jesus to those living in despair.</Heading>

			<Text size="l">
				Every day, we hold church outdoors in Houston to worship, pray, preach the gospel, and
				share a meal with people facing homelessness, addiction, and poverty. Your gift keeps us
				there.
			</Text>

			<div class="hero-actions">
				<Button
					href="https://www.paypal.com/donate/?hosted_button_id=CMTD9CKPZFAJU"
					block="mobile"
					target="_blank"
					rel="noopener noreferrer"
				>
					Donate<span class="visually-hidden"> (opens in a new tab)</span>
				</Button>
			</div>
		</div>

		<figure class="hero-photo">
			<img
				src="/images/prayer-circle-2.PNG"
				alt="A group of men and women holding hands in a prayer circle"
				width="1280"
				height="720"
				fetchpriority="high"
			/>
			<Text as="figcaption" variant="caption">Praying together at Church in the Field</Text>
		</figure>
	</div>
</section>

<HillsDivider groundColor="var(--color-surface)" />

<section class="aaron" aria-labelledby="aaron-title">
	<div class="aaron-inner">
		<div class="aaron-copy">
			<Text variant="eyebrow">Aaron's story</Text>
			<Heading level={2} id="aaron-title">The words he left behind</Heading>
			<Text size="l">
				Aaron Putnam spent ten years lost to drug addiction and homelessness. One night, bleeding on
				a Houston street, he cried out to Jesus to save him. A week later, he came to a 1000 Hills
				service, joined our discipleship home, and began to grow in the Lord.
			</Text>
			<Text size="l">
				Aaron was later murdered in downtown Houston, but the testimony he left behind still points
				people to Jesus. Help us reach the next person crying out for hope.
			</Text>
			<div class="aaron-actions">
				<Button
					href="https://www.paypal.com/donate/?hosted_button_id=CMTD9CKPZFAJU"
					block="mobile"
					target="_blank"
					rel="noopener noreferrer"
				>
					Donate<span class="visually-hidden"> (opens in a new tab)</span>
				</Button>
			</div>
			<Text size="s" class="aaron-book">
				Aaron's full testimony is
				<a href="https://www.amazon.com/dp/B0GW88RYCH" target="_blank" rel="noopener noreferrer"
					>published as a book<span class="visually-hidden"> (opens in a new tab)</span></a
				>.
			</Text>
		</div>

		<figure class="aaron-quote">
			<blockquote>
				<Text as="p" variant="caption" size="l" tone="default" measure={false}>
					"I am a new creation in Christ Jesus. He has given me a new beginning, a fresh start and a
					new way to look at life. I owe my life to Jesus Christ."
				</Text>
			</blockquote>
			<Text as="figcaption" variant="eyebrow">Aaron Putnam, Disciple of Jesus Christ</Text>
		</figure>
	</div>
</section>

<section class="disciples" aria-labelledby="disciples-title">
	<div class="disciples-inner">
		<figure class="disciples-photo">
			<div class="photo-placeholder">[Photo: the disciples together at the Disciple House]</div>
		</figure>

		<div class="disciples-copy">
			<Text variant="eyebrow">The Disciple House</Text>
			<Heading level={2} id="disciples-title">From the streets to a new life in Christ</Heading>
			<Text size="l">
				The men we call disciples once lived on the streets themselves. Now 1000 Hills gives them a
				home, meaningful work, and a place to grow in their faith.
			</Text>

			<ul class="disciples-list">
				{#each disciples as item (item.title)}
					<li>
						<Heading level={3} size="l">{item.title}</Heading>
						<Text>{item.text}</Text>
					</li>
				{/each}
			</ul>
		</div>
	</div>
</section>

<section class="church" aria-labelledby="church-title">
	<div class="church-inner">
		<div class="church-copy">
			<Text variant="eyebrow">Church in the Field</Text>
			<Heading level={2} id="church-title">A church service, every day of the year</Heading>
			<Text size="l">
				Each service includes praise and worship, preaching from God's Word, prayer, and a meal
				shared together. Everyone is welcome, whatever they're facing.
			</Text>
			<div class="church-actions">
				<Button href="/service" variant="secondary" block="mobile">See service times</Button>
			</div>
		</div>

		<figure class="church-video">
			<VideoEmbed provider="youtube" id="7Zq4LNAjkrs" title="A Church in the Field service" />
			<Text as="figcaption" size="s">
				Video by
				<a href="https://www.youtube.com/@cruhoustonvideos" target="_blank" rel="noopener noreferrer"
					>Cru Houston<span class="visually-hidden"> (opens in a new tab)</span></a
				>
			</Text>
		</figure>
	</div>
</section>

<!--
	V2 homepage sections, commented out while V3 sections are built (see CLAUDE.md → V3 plan).
	Their styles are still below; delete both once V3 replaces them.

<section class="happens" aria-labelledby="happens-title">
	<div class="happens-inner">
		<div class="happens-header">
			<Heading level={2} id="happens-title">What happens in the field</Heading>
			<Text size="l">
				Nothing fancy. Just neighbors, a meal, and the good news, every single day.
			</Text>
		</div>

		<ul class="cards">
			{#each happens as item (item.title)}
				<li class="card">
					<Heading level={3} size="l">{item.title}</Heading>
					<Text>{item.text}</Text>
				</li>
			{/each}
		</ul>
	</div>
</section>

<section class="donate" aria-labelledby="donate-title">
	<div class="donate-inner">
		<div class="donate-copy">
			<Heading level={2} id="donate-title" tone="on-accent">
				$100 feeds everyone in the field for one night.
			</Heading>
			<Text size="l" tone="on-accent-weak">
				Your gift feeds our neighbors and keeps Church in the Field going, night after night.
				Every dollar stays here in Houston.
			</Text>
		</div>

		<Button
			href="https://www.paypal.com/donate/?hosted_button_id=CMTD9CKPZFAJU"
			variant="inverse"
			block="mobile"
			target="_blank"
			rel="noopener noreferrer"
		>
			Give today<span class="visually-hidden"> (opens in a new tab)</span>
		</Button>
	</div>
</section>

<section class="meal" aria-label="A word about serving">
	<div class="meal-inner">
		<figure class="meal-photo">
			<div class="photo-placeholder">
				[Photo: a volunteer serving a plate of food to someone at Church in the Field]
			</div>
		</figure>

		<figure class="meal-copy">
			<blockquote>
				<Text as="p" variant="caption" size="l" tone="default" measure={false}>
					"For I was hungry and you gave me food, I was thirsty and you gave me drink, I was a
					stranger and you welcomed me."
				</Text>
			</blockquote>
			<Text as="figcaption" variant="eyebrow">Matthew 25:35 · ESV</Text>
		</figure>
	</div>
</section>
-->

<style>
	.visually-hidden {
		position: absolute;
		width: 1px;
		height: 1px;
		padding: 0;
		margin: -1px;
		overflow: hidden;
		clip: rect(0 0 0 0);
		white-space: nowrap;
		border: 0;
	}

	.hero {
		background: var(--color-background);
	}

	.hero-inner {
		max-width: var(--size-content-max);
		margin-inline: auto;
		padding: var(--space-xxxl) var(--size-gutter) var(--space-xxl);
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		gap: var(--space-xxl) 3.5rem;
	}

	.hero-copy {
		flex: 1 1 440px;
		min-width: 0;
		display: flex;
		flex-direction: column;
		gap: 1.375rem;
	}

	.hero-actions {
		display: flex;
		flex-wrap: wrap;
		gap: 0.875rem;
		padding-top: 0.375rem;
	}

	.hero-photo {
		flex: 1 1 420px;
		min-width: 0;
		margin: 0;
		display: flex;
		flex-direction: column;
		gap: 0.625rem;
	}

	.hero-photo :global(img) {
		display: block;
		width: 100%;
		height: auto;
		aspect-ratio: 4 / 3;
		object-fit: cover;
		border-radius: var(--border-radius);
	}

	.photo-placeholder {
		aspect-ratio: 4 / 3;
		display: flex;
		align-items: center;
		justify-content: center;
		padding: var(--space-xl);
		box-sizing: border-box;
		text-align: center;
		font-size: var(--font-size-m);
		line-height: 1.5;
		color: var(--color-text);
		background: var(--color-surface-placeholder);
		border: var(--border-width-strong) dashed var(--color-border-decorative);
		border-radius: var(--border-radius);
	}

	/* ---------- Aaron's story (white) ---------- */
	.aaron {
		background: var(--color-surface);
	}

	.aaron-inner {
		max-width: var(--size-content-max);
		margin-inline: auto;
		padding: var(--space-xxxl) var(--size-gutter);
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		gap: var(--space-xxl) 3.5rem;
	}

	.aaron-copy {
		flex: 1 1 440px;
		min-width: 0;
		display: flex;
		flex-direction: column;
		gap: var(--space-m);
	}

	.aaron-actions {
		padding-top: var(--space-xs);
	}

	.aaron-copy :global(.aaron-book a) {
		color: var(--color-text-link);
	}

	.aaron-quote {
		flex: 1 1 400px;
		min-width: 0;
		margin: 0;
		padding: var(--space-xl);
		display: flex;
		flex-direction: column;
		gap: var(--space-m);
		background: var(--color-surface-tint);
		border-radius: var(--border-radius);
	}

	.aaron-quote blockquote {
		margin: 0;
	}

	/* ---------- The disciples (mist) ---------- */
	.disciples {
		background: var(--color-background);
	}

	.disciples-inner {
		max-width: var(--size-content-max);
		margin-inline: auto;
		padding: var(--space-xxxl) var(--size-gutter);
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		gap: var(--space-xxl) 3.5rem;
	}

	.disciples-photo {
		flex: 1 1 420px;
		min-width: 0;
		margin: 0;
	}

	.disciples-copy {
		flex: 1 1 440px;
		min-width: 0;
		display: flex;
		flex-direction: column;
		gap: var(--space-m);
	}

	.disciples-list {
		margin: 0;
		padding: var(--space-xs) 0 0;
		list-style: none;
		display: flex;
		flex-direction: column;
		gap: var(--space-m);
	}

	.disciples-list li {
		display: flex;
		flex-direction: column;
		gap: var(--space-xxs);
		padding-left: var(--space-m);
		border-left: var(--border-width-strong) solid var(--color-border-decorative);
	}

	/* ---------- Church in the Field (feature / haze) ---------- */
	.church {
		background: var(--color-surface-feature);
	}

	.church-inner {
		max-width: var(--size-content-max);
		margin-inline: auto;
		padding: var(--space-xxxl) var(--size-gutter);
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		gap: var(--space-xxl) 3.5rem;
	}

	.church-copy {
		flex: 1 1 380px;
		min-width: 0;
		display: flex;
		flex-direction: column;
		gap: var(--space-m);
	}

	.church-actions {
		padding-top: var(--space-xs);
	}

	.church-video {
		flex: 1.4 1 480px;
		min-width: 0;
		margin: 0;
		display: flex;
		flex-direction: column;
		gap: var(--space-s);
	}

	.church-video a {
		color: var(--color-text-link);
	}

	/* ---------- V2 (commented out): What happens in the field (white) ---------- */
	.happens {
		background: var(--color-surface);
	}

	.happens-inner {
		max-width: var(--size-content-max);
		margin-inline: auto;
		padding: var(--space-xxxl) var(--size-gutter);
		display: flex;
		flex-direction: column;
		gap: var(--space-xl);
	}

	.happens-header {
		max-width: 40rem;
		display: flex;
		flex-direction: column;
		gap: var(--space-s);
	}

	.cards {
		margin: 0;
		padding: 0;
		list-style: none;
		display: flex;
		flex-wrap: wrap;
		gap: var(--space-m);
	}

	.card {
		flex: 1 1 260px;
		min-width: 0;
		padding: var(--space-l);
		display: flex;
		flex-direction: column;
		gap: var(--space-xs);
		background: var(--color-surface-tint);
		border-radius: var(--border-radius);
	}

	/* ---------- Donate (navy) ---------- */
	.donate {
		background: var(--color-surface-accent);
	}

	.donate-inner {
		max-width: var(--size-content-max);
		margin-inline: auto;
		padding: var(--space-xxxl) var(--size-gutter);
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		justify-content: space-between;
		gap: var(--space-xl);
	}

	.donate-copy {
		flex: 1 1 520px;
		min-width: 0;
		display: flex;
		flex-direction: column;
		gap: var(--space-m);
	}

	/* ---------- A word about serving (mist) ---------- */
	.meal {
		background: var(--color-background);
	}

	.meal-inner {
		max-width: var(--size-content-max);
		margin-inline: auto;
		padding: var(--space-xxxl) var(--size-gutter);
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		gap: var(--space-xxl) 3.5rem;
	}

	.meal-photo {
		flex: 1 1 420px;
		min-width: 0;
		margin: 0;
	}

	.meal-copy {
		flex: 1 1 440px;
		min-width: 0;
		margin: 0;
		display: flex;
		flex-direction: column;
		gap: var(--space-xs);
	}

	.meal-copy blockquote {
		margin: 0;
	}

	@media (max-width: 900px) {
		.hero-inner {
			padding: 2.5rem var(--space-m) var(--space-xl);
		}
		.aaron-inner,
		.disciples-inner,
		.church-inner,
		.happens-inner,
		.donate-inner,
		.meal-inner {
			padding-inline: var(--space-m);
		}
	}
</style>
