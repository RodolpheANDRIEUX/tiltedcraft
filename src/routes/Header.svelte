<script>
	import IconeDiscord from '$lib/IconeDiscord.svelte';
	import { DISCORD } from '$lib/liens.js';
</script>

<header>
	<div class="interieur">
		<a href="/" class="marque">TILTEDCRAFT</a>

		<nav aria-label="Principal">
			<a href="#rejoindre" class="lien">Rejoindre</a>
			<a href={DISCORD} target="_blank" rel="noopener noreferrer" class="bouton bouton-discord petit">
				<IconeDiscord taille={18} />
				Discord
			</a>
		</nav>
	</div>
</header>

<style>
	header {
		position: fixed;
		inset: 0 0 auto 0;
		z-index: 100;
		height: var(--entete);
		background: var(--nuit);
		border-bottom: 1px solid var(--ligne);
	}

	.interieur {
		max-width: var(--largeur);
		height: 100%;
		margin: 0 auto;
		padding: 0 var(--marge);
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 1rem;
	}

	.marque {
		font-weight: 800;
		font-stretch: 125%;
		font-size: 1.15rem;
		text-decoration: none;
	}

	nav {
		display: flex;
		align-items: center;
		gap: 1.25rem;
	}

	.lien {
		font-weight: 600;
		text-decoration: none;
		color: var(--sable-2);
	}

	.lien:hover { color: var(--sable); }

	@media (max-width: 480px) {
		.lien { display: none; }
	}

	.petit {
		min-height: 40px;
		padding: 0 1rem;
		font-size: 0.9375rem;
	}
</style>
