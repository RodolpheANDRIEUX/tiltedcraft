<script>
	import { DISCORD } from '$lib/liens.js';
</script>

<footer>
	<div class="interieur">
		<span class="marque">TILTEDCRAFT</span>
		<p>Serveur Minecraft 26.3 sur Fabric. Accès sur liste blanche, par le <a href={DISCORD} target="_blank" rel="noopener noreferrer">Discord</a>.</p>
	</div>
</footer>

<style>
	footer {
		border-top: 1px solid var(--ligne);
		padding: 2rem 0;
		color: var(--sable-2);
		font-size: 0.9375rem;
	}

	.interieur {
		max-width: var(--largeur);
		margin: 0 auto;
		padding: 0 var(--marge);
		display: flex;
		align-items: baseline;
		justify-content: space-between;
		gap: 0.5rem 2rem;
		flex-wrap: wrap;
	}

	.marque {
		font-weight: 800;
		font-stretch: 125%;
		color: var(--sable);
	}

	a { color: var(--sable); }
</style>
