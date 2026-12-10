<script>
	import IconeDiscord from '$lib/IconeDiscord.svelte';
	import { DISCORD } from '$lib/liens.js';

	// Chiffres relevés le 2026-12-09 : rayon Voxy des instances (16,125 et 8,75 sections de 32 chunks),
	// mods du pack, régions générées dans l'Overworld (7 511 × 512 × 512 blocs), pas de bordure.
	const chiffres = [
		{ valeur: '516', unite: 'chunks', texte: 'de paysage visible au loin, soit 8 km (280 sur l’instance Low)' },
		{ valeur: '118', unite: 'mods', texte: 'le même pack pour tout le monde, mis à jour à chaque lancement' },
		{ valeur: '2 000', unite: 'km²', texte: 'de monde déjà généré, et aucune bordure' },
	];

	const galerie = [
		{ nom: 'vallee',     alt: 'Vallée brumeuse au soleil, rivière et forêts' },
		{ nom: 'savane',     alt: 'Rivière de savane au coucher du soleil' },
		{ nom: 'plage',      alt: 'Plage de sable blanc et arbres de savane' },
		{ nom: 'neige',      alt: 'Plaine enneigée et montagnes au loin' },
		{ nom: 'crepuscule', alt: 'Forêt de sapins et rivière au crépuscule' },
		{ nom: 'nuit',       alt: 'Nuit étoilée et portail du Nether' },
	];

	// Une instance de plus = une entrée de plus : les cartes se rangent seules.
	const instances = [
		{
			nom: 'TILTEDCRAFT2',
			pour: 'Recommandée',
			recommandee: true,
			lien: 'https://tiltedcraft.fr/pack/TILTEDCRAFT2.zip',
			lignes: [
				['Shader', 'Complementary + Euphoria Patches, tous les effets'],
				['Distance de rendu', '12 chunks'],
				['Paysage lointain', '516 chunks, environ 8 km'],
				['Mémoire réservée au jeu', '16 Go'],
			],
		},
		{
			nom: 'TILTEDCRAFT2 - Low',
			pour: 'PC modeste',
			recommandee: false,
			lien: 'https://tiltedcraft.fr/pack/TILTEDCRAFT2-Low.zip',
			lignes: [
				['Shader', 'Le même, allégé : ombres courtes, effets réduits'],
				['Distance de rendu', '8 chunks'],
				['Paysage lointain', '280 chunks, environ 4,5 km'],
				['Mémoire réservée au jeu', '12 Go'],
			],
		},
	];

	let copie = $state(null);
	let minuteur;

	async function copier(lien) {
		try {
			await navigator.clipboard.writeText(lien);
		} catch {
			const zone = document.createElement('textarea');
			zone.value = lien;
			document.body.appendChild(zone);
			zone.select();
			document.execCommand('copy');
			zone.remove();
		}
		copie = lien;
		clearTimeout(minuteur);
		minuteur = setTimeout(() => (copie = null), 2500);
	}

	let dialogue;
	let ouverte = $state(-1);

	function ouvrir(i) {
		ouverte = i;
		dialogue.showModal();
	}

	function changer(pas) {
		ouverte = (ouverte + pas + galerie.length) % galerie.length;
	}

	function touche(e) {
		if (e.key === 'ArrowRight') changer(1);
		if (e.key === 'ArrowLeft') changer(-1);
	}
</script>

<svelte:head>
	<link rel="preload" as="image" href="/images/hero-2400.webp"
		imagesrcset="/images/hero-1200.webp 1200w, /images/hero-2400.webp 2400w" imagesizes="100vw" />
</svelte:head>


<!-- ─── Premier écran : celui d'avant la refonte du 2026-12-09, remis à sa demande le 2026-12-10 ─── -->
<section class="hero">
	<div class="hero-bg" aria-hidden="true">
		<img
			src="/images/hero-2400.webp"
			srcset="/images/hero-1200.webp 1200w, /images/hero-2400.webp 2400w"
			sizes="100vw"
			alt=""
			class="hero-bg-img"
			fetchpriority="high"
		/>
		<div class="hero-bg-gradient"></div>
	</div>

	<div class="hero-inner">
		<p class="badge">Minecraft 26.3 &nbsp;·&nbsp; Fabric &nbsp;·&nbsp; Vanilla++</p>

		<h1>TILTED<span class="h1-accent">CRAFT</span></h1>

		<p class="tagline">
			Pas un modpack RPG, pas un serveur moddé classique.<br />
			<span class="tagline-em">Juste du Minecraft… comme si Mojang avait sorti Minecraft&nbsp;2.</span>
		</p>

		<a href={DISCORD} target="_blank" rel="noopener noreferrer" class="btn-discord large">
			<IconeDiscord taille={22} />
			Rejoindre sur Discord
		</a>
	</div>

	<div class="scroll-cta" aria-hidden="true">
		<span class="scroll-text">Scroll</span>
		<div class="scroll-arrow">
			<svg width="16" height="24" viewBox="0 0 16 24" fill="none"><path d="M8 0v20M1 13l7 7 7-7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
		</div>
	</div>
</section>

<section id="chiffres" class="chiffres-section container" aria-label="En chiffres">
	<ul class="chiffres">
		{#each chiffres as c}
			<li>
				<p class="valeur">{c.valeur} <span>{c.unite}</span></p>
				<p class="texte">{c.texte}</p>
			</li>
		{/each}
	</ul>
</section>


<!-- ─── Captures en jeu ─── -->
<section class="galerie" aria-labelledby="titre-galerie">
	<h2 id="titre-galerie" class="sr-only">Captures en jeu</h2>
	<ul>
		{#each galerie as g, i}
			<li>
				<button onclick={() => ouvrir(i)} aria-label="Agrandir : {g.alt}">
					<img
						src="/images/galerie/{g.nom}-1200.webp"
						srcset="/images/galerie/{g.nom}-1200.webp 1200w, /images/galerie/{g.nom}.webp 2000w"
						sizes="(max-width: 700px) 100vw, 50vw"
						width="1200" height="502"
						alt={g.alt}
						loading="lazy"
					/>
				</button>
			</li>
		{/each}
	</ul>
</section>

<dialog
	bind:this={dialogue}
	class="visionneuse"
	aria-label="Capture en grand"
	onclose={() => (ouverte = -1)}
	onclick={(e) => e.target === dialogue && dialogue.close()}
	onkeydown={touche}
>
	{#if ouverte >= 0}
		<img src="/images/galerie/{galerie[ouverte].nom}.webp" alt={galerie[ouverte].alt} />
		<p class="legende">{galerie[ouverte].alt} <span>{ouverte + 1} / {galerie.length}</span></p>
	{/if}
	<button class="nav precedente" onclick={() => changer(-1)} aria-label="Capture précédente">
		<svg width="22" height="22" viewBox="0 0 24 24" fill="none" aria-hidden="true"><path d="M15 5l-7 7 7 7" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
	</button>
	<button class="nav suivante" onclick={() => changer(1)} aria-label="Capture suivante">
		<svg width="22" height="22" viewBox="0 0 24 24" fill="none" aria-hidden="true"><path d="M9 5l7 7-7 7" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
	</button>
	<button class="fermer" onclick={() => dialogue.close()} aria-label="Fermer">
		<svg width="20" height="20" viewBox="0 0 24 24" fill="none" aria-hidden="true"><path d="M5 5l14 14M19 5L5 19" stroke="currentColor" stroke-width="2" stroke-linecap="round"/></svg>
	</button>
</dialog>


<!-- ─── Rejoindre ─── -->
<section id="rejoindre" class="rejoindre">
	<div class="container">
		<h2 class="titre-rejoindre">Rejoindre en 3&nbsp;étapes</h2>

		<ol class="etapes">
			<li class="etape">
				<span class="numero" aria-hidden="true">1</span>
				<div class="corps">
					<h3>Installer Prism Launcher</h3>
					<p>C’est le launcher qui installe le modpack et le garde à jour. Une fois installé, connecte-toi avec ton compte Minecraft.</p>
					<a href="https://prismlauncher.org/" target="_blank" rel="noopener noreferrer" class="bouton bouton-contour">
						prismlauncher.org
						<svg width="16" height="16" viewBox="0 0 24 24" fill="none" aria-hidden="true"><path d="M14 4h6v6M20 4l-9 9M18 14v5a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1V7a1 1 0 0 1 1-1h5" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
					</a>
				</div>
			</li>

			<li class="etape">
				<span class="numero" aria-hidden="true">2</span>
				<div class="corps">
					<h3>Importer le modpack</h3>
					<p>
						Copie le lien de ton instance. Dans Prism, clique sur <strong>Add Instance</strong>, puis <strong>Import</strong>,
						colle le lien et valide. Le premier lancement télécharge le modpack, ensuite il se met à jour tout seul.
					</p>

					<div class="instances">
						{#each instances as inst}
							<article class="instance" class:recommandee={inst.recommandee}>
								<header>
									<h4>{inst.nom}</h4>
									<span class="pour">{inst.pour}</span>
								</header>
								{#each inst.lignes as [cle, val]}
									<div class="ligne">
										<span class="cle">{cle}</span>
										<span class="val">{val}</span>
									</div>
								{/each}
								<div class="lien">
									<code>{inst.lien}</code>
									<button
										class="copier"
										class:fait={copie === inst.lien}
										onclick={() => copier(inst.lien)}
										aria-label="Copier le lien de {inst.nom}"
									>
										{#if copie === inst.lien}
											<svg width="18" height="18" viewBox="0 0 24 24" fill="none" aria-hidden="true"><path d="M5 12.5l4.5 4.5L19 7.5" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/></svg>
											Lien copié
										{:else}
											<svg width="18" height="18" viewBox="0 0 24 24" fill="none" aria-hidden="true"><rect x="8" y="8" width="12" height="12" rx="2" stroke="currentColor" stroke-width="2"/><path d="M16 8V5a1 1 0 0 0-1-1H5a1 1 0 0 0-1 1v10a1 1 0 0 0 1 1h3" stroke="currentColor" stroke-width="2"/></svg>
											Copier le lien
										{/if}
									</button>
								</div>
							</article>
						{/each}
					</div>
					<p class="note">Les deux instances ont les mêmes 118 mods et vont sur le même serveur. Tu peux installer les deux et changer quand tu veux.</p>
					<p class="sr-only" aria-live="polite">{copie ? 'Lien copié' : ''}</p>
				</div>
			</li>

			<li class="etape">
				<span class="numero" aria-hidden="true">3</span>
				<div class="corps">
					<h3>Se connecter</h3>
					<p>Rejoins le Discord et écris ton pseudo Minecraft dans le salon <strong>#whitelist</strong>.</p>
					<a href={DISCORD} target="_blank" rel="noopener noreferrer" class="bouton bouton-discord">
						<IconeDiscord taille={20} />
						Rejoindre le Discord
					</a>
					<p>Une fois ajouté, lance l’instance : TiltedCraft&nbsp;2 est déjà dans <strong>Multijoueur</strong>. Le paysage lointain arrive tout seul depuis le serveur.</p>
					<p class="note">Un souci ? Demande à <strong>@Tilted bot</strong> sur le Discord.</p>
				</div>
			</li>
		</ol>
	</div>
</section>


<style>
/* ─── Premier écran (repris tel quel d'avant la refonte ; le fondu va vers le fond actuel) ─── */
.hero {
	min-height: 100vh;
	display: flex;
	flex-direction: column;
	align-items: center;
	justify-content: center;
	text-align: center;
	padding: 8rem var(--gap) 6rem;
	position: relative;
	font-family: var(--font-head);
	line-height: 1.65;
}

.hero-bg {
	position: absolute;
	inset: 0;
	z-index: 0;
	overflow: hidden;
}

.hero-bg-img {
	width: 100%;
	height: 100%;
	object-fit: cover;
	object-position: center;
}

.hero-bg-gradient {
	position: absolute;
	inset: 0;
	background:
		linear-gradient(to top,    rgba(15,26,22,1) 0%, rgba(15,26,22,0.7) 25%, transparent 55%),
		linear-gradient(to bottom, rgba(5,5,8,0.75) 0%, transparent 30%);
}

.hero-inner {
	position: relative;
	z-index: 2;
	display: flex;
	flex-direction: column;
	align-items: center;
}

.badge {
	font-family: var(--font-mono);
	font-size: 0.7rem;
	letter-spacing: 0.14em;
	text-transform: uppercase;
	color: var(--gold);
	border: 1px solid var(--gold-dim);
	padding: 0.38rem 1.1rem;
	border-radius: 2rem;
	margin-bottom: 2.5rem;
	display: inline-block;
	background: rgba(5,5,8,0.55);
	backdrop-filter: blur(6px);
	-webkit-backdrop-filter: blur(6px);
}

.hero h1 {
	font-size: clamp(2.8rem, 9vw, 9.5rem);
	font-weight: 800;
	font-stretch: normal;
	line-height: 1;
	letter-spacing: -0.04em;
	text-transform: uppercase;
	margin-bottom: 2rem;
	color: var(--white);
	white-space: nowrap;
	text-shadow: 0 2px 24px rgba(0,0,0,0.2), 0 0 60px rgba(0,0,0,0.5);
}

.h1-accent {
	display: inline;
	color: var(--white);
}

.tagline {
	font-size: clamp(1rem, 2.2vw, 1.2rem);
	color: rgba(240,240,240,0.92);
	line-height: 1.7;
	max-width: 600px;
	margin-bottom: 2.5rem;
	text-shadow: 0 1px 12px rgba(0,0,0,0.5), 0 2px 4px rgba(0,0,0,0.8);
}

.tagline-em {
	color: var(--white);
	font-weight: 500;
}

.hero::after {
	content: '';
	position: absolute;
	bottom: -6rem;
	left: 0;
	right: 0;
	height: 6rem;
	background: linear-gradient(to bottom, var(--nuit), transparent);
	pointer-events: none;
	z-index: 3;
}

.scroll-cta {
	position: absolute;
	bottom: 2rem;
	left: 50%;
	transform: translateX(-50%);
	display: flex;
	flex-direction: column;
	align-items: center;
	gap: 0.4rem;
	color: rgba(240,240,240,0.35);
	animation: scroll-fade 2.5s ease-in-out infinite;
}

.scroll-text {
	font-family: var(--font-mono);
	font-size: 0.62rem;
	letter-spacing: 0.2em;
	text-transform: uppercase;
}

.scroll-arrow {
	animation: scroll-bounce 2.5s ease-in-out infinite;
}

@keyframes scroll-fade {
	0%, 100% { opacity: 0.4; }
	50%       { opacity: 0.9; }
}

@keyframes scroll-bounce {
	0%, 100% { transform: translateY(0); }
	50%       { transform: translateY(5px); }
}

@media (max-width: 600px) {
	.hero h1 { font-size: clamp(2.8rem, 14vw, 5rem); white-space: normal; }
}

/* ─── Chiffres ─── */
.chiffres-section {
	padding-top: 5rem;
	padding-bottom: clamp(3rem, 7vw, 5rem);
}

.chiffres {
	list-style: none;
	display: grid;
	grid-template-columns: repeat(3, 1fr);
	border-top: 1px solid var(--ligne);
}

.chiffres li {
	padding: 1.5rem 1.5rem 0 0;
}

.chiffres li + li {
	padding-left: 1.5rem;
	border-left: 1px solid var(--ligne);
}

.valeur {
	font-size: clamp(2rem, 4.5vw, 3.25rem);
	font-weight: 800;
	font-stretch: 125%;
	line-height: 1;
	color: var(--soleil);
	font-variant-numeric: tabular-nums;
}

.valeur span {
	font-size: 0.45em;
	font-stretch: 100%;
	font-weight: 700;
	color: var(--sable);
}

.texte {
	margin-top: 0.6rem;
	color: var(--sable-2);
	font-size: 0.9375rem;
	max-width: 18rem;
}

/* ─── Galerie ─── */
.galerie ul {
	list-style: none;
	display: grid;
	grid-template-columns: repeat(2, 1fr);
	gap: 4px;
}

.galerie button {
	display: block;
	width: 100%;
	cursor: zoom-in;
	background: var(--sous-bois);
}

.galerie img {
	width: 100%;
	height: auto;
	aspect-ratio: 1200 / 502;
	object-fit: cover;
}

.galerie button:hover img { filter: brightness(1.08); }

.galerie button:focus-visible {
	outline-offset: -4px;
	border-radius: 0;
}

/* ─── Visionneuse ─── */
.visionneuse {
	width: 100vw;
	height: 100vh;
	max-width: none;
	max-height: none;
	border: none;
	padding: 3.5rem 4.5rem 4rem;
	background: transparent;
	color: var(--sable);
}

.visionneuse[open] {
	display: grid;
	place-items: center;
}

.visionneuse::backdrop {
	background: rgba(9, 14, 12, 0.95);
}

.visionneuse img {
	max-width: 100%;
	max-height: calc(100vh - 8rem);
	object-fit: contain;
}

.legende {
	position: fixed;
	left: 0;
	right: 0;
	bottom: 1.25rem;
	text-align: center;
	font-size: 0.9375rem;
	color: var(--sable-2);
}

.legende span { margin-left: 0.75rem; }

.visionneuse button {
	position: fixed;
	width: 48px;
	height: 48px;
	display: grid;
	place-items: center;
	border-radius: 6px;
	background: var(--sous-bois);
	border: 1px solid var(--ligne);
}

.visionneuse button:hover { background: var(--mousse); }

.fermer { top: 1rem; right: 1rem; }
.precedente { left: 1rem; top: 50%; translate: 0 -50%; }
.suivante { right: 1rem; top: 50%; translate: 0 -50%; }

/* ─── Rejoindre ─── */
.rejoindre {
	padding: clamp(4rem, 9vw, 7rem) 0 clamp(3rem, 7vw, 5rem);
}

.titre-rejoindre {
	font-size: clamp(2.25rem, 6vw, 4.25rem);
	margin-bottom: clamp(2.5rem, 6vw, 4rem);
}

.etapes {
	list-style: none;
}

.etape {
	position: relative;
	display: grid;
	grid-template-columns: 3.5rem 1fr;
	column-gap: clamp(1.25rem, 3vw, 2.25rem);
	padding-bottom: clamp(3rem, 6vw, 4.5rem);
}

/* trait qui relie les numéros */
.etape:not(:last-child)::before {
	content: '';
	position: absolute;
	left: calc(1.75rem - 1px);
	top: 4.25rem;
	bottom: 0.75rem;
	width: 2px;
	background: var(--ligne);
}

.numero {
	width: 3.5rem;
	height: 3.5rem;
	display: grid;
	place-items: center;
	background: var(--soleil);
	color: var(--encre);
	font-size: 1.75rem;
	font-weight: 800;
	font-stretch: 125%;
	line-height: 1;
}

.corps {
	min-width: 0;
	padding-top: 0.35rem;
}

.corps > * + * { margin-top: 1rem; }

h3 {
	font-size: clamp(1.5rem, 3vw, 2rem);
}

.corps > p {
	max-width: 40rem;
	color: var(--sable-2);
}

.corps strong {
	color: var(--sable);
	font-weight: 700;
}

.corps > .bouton { margin-top: 1.25rem; }

.note {
	font-size: 0.9375rem;
}

/* comparatif des instances */
.instances {
	margin-top: 1.75rem;
	display: grid;
	grid-template-columns: repeat(auto-fit, minmax(min(100%, 300px), 1fr));
	gap: 1rem;
}

.instance {
	display: grid;
	grid-row: span 6;
	grid-template-rows: subgrid;
	row-gap: 0;
	background: var(--sous-bois);
	border: 1px solid var(--ligne);
	border-radius: 8px;
	overflow: hidden;
}

.instance.recommandee {
	border-color: var(--soleil);
}

.instance header {
	display: flex;
	align-items: baseline;
	justify-content: space-between;
	gap: 0.75rem;
	flex-wrap: wrap;
	padding: 1.25rem 1.25rem 1rem;
}

h4 {
	font-size: 1.2rem;
	font-weight: 800;
	font-stretch: 125%;
	line-height: 1.15;
}

.pour {
	font-size: 0.875rem;
	font-weight: 700;
	color: var(--sable-2);
}

.recommandee .pour { color: var(--soleil); }

.ligne {
	padding: 0.7rem 1.25rem;
	border-top: 1px solid var(--ligne);
	display: flex;
	flex-direction: column;
	gap: 0.1rem;
}

.cle {
	font-size: 0.8125rem;
	color: var(--sable-2);
}

.val {
	font-weight: 600;
}

.lien {
	display: flex;
	flex-direction: column;
	gap: 0.75rem;
	padding: 1rem 1.25rem 1.25rem;
	border-top: 1px solid var(--ligne);
	background: var(--mousse);
}

.lien code {
	font-family: var(--mono);
	font-size: 0.8125rem;
	color: var(--sable-2);
	overflow-wrap: anywhere;
	user-select: all;
}

.copier {
	display: flex;
	align-items: center;
	justify-content: center;
	gap: 0.45rem;
	min-height: 44px;
	padding: 0 1rem;
	border-radius: 6px;
	font-weight: 700;
	font-size: 0.9375rem;
	background: var(--soleil);
	color: var(--encre);
	transition: background-color 0.15s;
}

.copier:hover { background: var(--soleil-clair); }

.copier.fait {
	background: var(--sable);
}

/* ─── Petits écrans ─── */
@media (max-width: 700px) {
	.chiffres {
		grid-template-columns: 1fr;
	}

	.chiffres li,
	.chiffres li + li {
		padding: 1.25rem 0;
		border-left: none;
		border-bottom: 1px solid var(--ligne);
	}

	.texte { max-width: none; }

	.galerie ul { grid-template-columns: 1fr; }

	.etape {
		grid-template-columns: 2.75rem 1fr;
	}

	.numero {
		width: 2.75rem;
		height: 2.75rem;
		font-size: 1.4rem;
	}

	.etape:not(:last-child)::before {
		left: calc(1.375rem - 1px);
		top: 3.5rem;
	}

	.instances { gap: 1.25rem; }

	.instance { grid-row: auto; grid-template-rows: none; }

	.visionneuse { padding: 4rem 0.75rem 5rem; }

	.precedente, .suivante { top: auto; bottom: 3.5rem; translate: none; }
}
</style>
