<script>
	import { onMount } from 'svelte';
	import IconeDiscord from '$lib/IconeDiscord.svelte';
	import { DISCORD } from '$lib/liens.js';

	// Choisis par Rodolphe le 2026-12-10. Distance : le serveur envoie le paysage lointain jusqu'à 1 024 chunks
	// (voxygen radius et VSS lod.distance de l'Overworld), soit 16 384 blocs. Mods : le pack. Temps : son estimation.
	const chiffres = [
		{ n: 16384, unite: 'blocs', texte: 'de distance de vue au maximum, soit 1 024 chunks de paysage autour de toi' },
		{ n: 118, unite: 'mods', texte: 'le même pack pour tout le monde, mis à jour à chaque lancement' },
		{ n: 60, unite: 'secondes', texte: 'pour jouer, téléchargement et installation compris' },
	];

	let blocChiffres;

	function compter(el, cible, duree = 1600) {
		const debut = performance.now();
		const pas = (maintenant) => {
			const p = Math.min((maintenant - debut) / duree, 1);
			el.textContent = Math.round((1 - (1 - p) ** 3) * cible).toLocaleString('fr-FR');
			if (p < 1) requestAnimationFrame(pas);
		};
		requestAnimationFrame(pas);
	}

	onMount(() => {
		if (matchMedia('(prefers-reduced-motion: reduce)').matches) return;
		const observateur = new IntersectionObserver(([e]) => {
			if (!e.isIntersecting) return;
			observateur.disconnect();
			blocChiffres.querySelectorAll('[data-n]').forEach((el) => compter(el, Number(el.dataset.n)));
		}, { threshold: 0.4 });
		observateur.observe(blocChiffres);
		return () => observateur.disconnect();
	});

	// La première s'affiche en grand, les autres sur 2 colonnes. Fichiers tirés des captures d'origine (3440×1440) :
	// {nom}-1440.avif pour la page, {nom}-3440.avif pour le plein écran, {nom}.webp pour les navigateurs sans AVIF.
	const galerie = [
		{ nom: 'end',        alt: 'L’End : trou noir, piliers d’obsidienne et dragon' },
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
			icone: '💎',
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
			icone: '🍃',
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

	// packs faits par Rodolphe pour macOS (2026-12-12), leurs propres versions de mods
	const instancesMac = [
		{
			nom: 'TILTEDCRAFT2 - Mac',
			icone: '🍎',
			pour: 'Conseillée sur Mac',
			recommandee: true,
			lien: 'https://tiltedcraft.fr/pack/TILTEDCRAFT2-Mac.zip',
			lignes: [
				['Shader', 'Solas'],
				['Distance de rendu', '8 chunks'],
				['Paysage lointain', '256 chunks avec Distant Horizons, environ 4 km'],
				['Mémoire réservée au jeu', '8 Go'],
			],
		},
		{
			nom: 'TILTEDCRAFT2 - Mac EP',
			icone: '🌙',
			pour: 'Variante OpenGL',
			recommandee: false,
			lien: 'https://tiltedcraft.fr/pack/TILTEDCRAFT2-Mac-EP.zip',
			lignes: [
				['Shader', 'Complementary + Euphoria Patches'],
				['Distance de rendu', '8 chunks'],
				['Paysage lointain', '256 chunks avec Distant Horizons, environ 4 km'],
				['Mémoire réservée au jeu', '8 Go'],
			],
		},
		{
			nom: 'TILTEDCRAFT2 - Mac Voxy Metal',
			icone: '🧪',
			pour: 'Expérimentale, Apple Silicon',
			recommandee: false,
			lien: 'https://tiltedcraft.fr/pack/TILTEDCRAFT2-Mac-VoxyMetal.zip',
			lignes: [
				['Shader', 'Complementary + Euphoria Patches'],
				['Distance de rendu', '8 chunks'],
				['Paysage lointain', '280 chunks avec Voxy Metal, environ 4,5 km'],
				['Mémoire réservée au jeu', '8 Go'],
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

	let vignettes, dialogue, scene, bande;
	let ouverte = $state(-1);
	let dejaOuverte = $state(false); // les grandes images ne se chargent qu'à la première ouverture
	let taille = '';

	const mesure = () => `${bande.clientWidth}x${bande.clientHeight}`;

	// La bande défile en largeur, ou en hauteur sur un téléphone tenu droit : l'autre axe reste à 0.
	function aller(i, behavior = 'instant') {
		ouverte = i;
		bande.scrollTo({ left: i * bande.clientWidth, top: i * bande.clientHeight, behavior });
	}

	function ouvrir(i) {
		dialogue.showModal();
		// au doigt : vrai plein écran, sans les barres du navigateur (refusé sur iPhone, la visionneuse suffit)
		if (matchMedia('(pointer: coarse)').matches) scene.requestFullscreen?.({ navigationUI: 'hide' }).catch(() => {});
		dejaOuverte = true;
		taille = mesure();
		aller(i);
	}

	function fermee() {
		// on retrouve dans la page la photo qu'on regardait
		vignettes.children[ouverte]?.scrollIntoView({ block: 'nearest', behavior: 'instant' });
		ouverte = -1;
		if (document.fullscreenElement) document.exitFullscreen();
	}

	function changer(pas) {
		const i = (ouverte + pas + galerie.length) % galerie.length;
		aller(i, Math.abs(i - ouverte) === 1 ? 'smooth' : 'instant');
	}

	function suivre() {
		if (ouverte < 0 || mesure() !== taille) return; // téléphone qui tourne : `recaler` s'en charge
		const i = Math.round(Math.max(bande.scrollLeft / bande.clientWidth, bande.scrollTop / bande.clientHeight));
		if (i !== ouverte) ouverte = i;
	}

	function recaler(noeud) {
		const observateur = new ResizeObserver(() => {
			if (ouverte < 0 || mesure() === taille) return;
			taille = mesure();
			aller(ouverte);
		});
		observateur.observe(noeud);
		return { destroy: () => observateur.disconnect() };
	}

	function touche(e) {
		if (e.key !== 'ArrowRight' && e.key !== 'ArrowLeft') return;
		e.preventDefault();
		changer(e.key === 'ArrowRight' ? 1 : -1);
	}
</script>

<svelte:head>
	<link rel="preload" as="image" type="image/avif" media="(max-aspect-ratio: 3/5)" href="/images/hero-portrait.avif" />
	<link rel="preload" as="image" type="image/avif" media="not all and (max-aspect-ratio: 3/5)" href="/images/hero-2400.avif"
		imagesrcset="/images/hero-2400.avif 2400w, /images/hero-3440.avif 3440w" imagesizes="max(100vw, 239vh)" />
</svelte:head>


<!-- ─── Premier écran : celui d'avant la refonte du 2026-12-09, remis à sa demande le 2026-12-10 ─── -->
<section class="hero">
	<div class="hero-bg" aria-hidden="true">
		<picture>
			<source type="image/avif" media="(max-aspect-ratio: 3/5)" srcset="/images/hero-portrait.avif" />
			<source type="image/avif" srcset="/images/hero-2400.avif 2400w, /images/hero-3440.avif 3440w" sizes="max(100vw, 239vh)" />
			<img src="/images/hero-2400.webp" alt="" class="hero-bg-img" fetchpriority="high" />
		</picture>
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
	<ul class="chiffres" bind:this={blocChiffres}>
		{#each chiffres as c}
			<li>
				<p class="valeur"><span data-n={c.n}>{c.n.toLocaleString('fr-FR')}</span> <span class="unite">{c.unite}</span></p>
				<p class="texte">{c.texte}</p>
			</li>
		{/each}
	</ul>
</section>


<!-- ─── Captures en jeu ─── -->
<section class="galerie" aria-labelledby="titre-galerie">
	<h2 id="titre-galerie" class="sr-only">Captures en jeu</h2>
	<ul bind:this={vignettes}>
		{#each galerie as g, i}
			<li class:grande={i === 0}>
				<button onclick={() => ouvrir(i)} aria-label="Agrandir : {g.alt}">
					<picture>
						<source
							type="image/avif"
							srcset="/images/galerie/{g.nom}-1440.avif 1440w, /images/galerie/{g.nom}-3440.avif 3440w"
							sizes={i === 0 ? '(max-width: 700px) 100vw, min(100vw, 1040px)' : '(max-width: 700px) 100vw, min(50vw, 520px)'}
						/>
						<img src="/images/galerie/{g.nom}.webp" width="1440" height="603" alt={g.alt} loading="lazy" />
					</picture>
				</button>
			</li>
		{/each}
	</ul>
</section>

<dialog
	bind:this={dialogue}
	class="visionneuse"
	aria-label="Capture en grand"
	onclose={fermee}
	onclick={(e) => !e.target.closest('img, button') && dialogue.close()}
	onkeydown={touche}
>
	<div class="scene" bind:this={scene} onfullscreenchange={() => !document.fullscreenElement && dialogue.close()}>
		<ul class="bande" bind:this={bande} onscroll={suivre} use:recaler>
			{#each galerie as g}
				<li>
					{#if dejaOuverte}
						<picture>
							<source type="image/avif" srcset="/images/galerie/{g.nom}-3440.avif" />
							<img src="/images/galerie/{g.nom}.webp" alt={g.alt} loading="lazy" style:background-image="url(/images/galerie/{g.nom}-1440.avif)" />
						</picture>
					{/if}
				</li>
			{/each}
		</ul>
		{#if ouverte >= 0}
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
	</div>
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

					{#snippet carte(inst)}
							<article class="instance" class:recommandee={inst.recommandee}>
								<header>
									<h4><span class="icone" aria-hidden="true">{inst.icone}</span> {inst.nom}</h4>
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
					{/snippet}

					<div class="instances">
						{#each instances as inst}{@render carte(inst)}{/each}
					</div>
					<p class="note">Les deux instances ont les mêmes 118 mods et vont sur le même serveur. Tu peux installer les deux et changer quand tu veux.</p>

					<h4 class="titre-mac">Sur Mac</h4>
					<div class="instances">
						{#each instancesMac as inst}{@render carte(inst)}{/each}
					</div>
					<p class="note">Faites pour macOS, avec leurs propres versions de mods, sur le même serveur. Voxy Metal est un portage non officiel, pour les Mac Apple Silicon seulement.</p>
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
				</div>
			</li>
		</ol>
	</div>
</section>

<!-- ─── Mia ─── -->
<section class="mia" aria-labelledby="titre-mia">
	<div class="container mia-grille">
		<div class="mia-texte">
			<h2 id="titre-mia">Mia, l’IA du serveur</h2>
			<p class="mia-intro">
				MiaCraft vit dans le chat du jeu et sur le Discord. Appelle-la « Mia » : elle répond, en peu de mots et avec un humour un peu sec.
			</p>
			<ul class="mia-points">
				<li><strong>En jeu</strong>, elle accueille les nouveaux et commente parfois une mort ou un beau succès.</li>
				<li><strong>Sur Discord</strong>, tague <strong>@Tilted bot</strong> : une stat, un classement, l’heure ou la météo en jeu, un mod.</li>
				<li><strong>Elle se souvient</strong> : après chaque soirée, elle note ce qui s’est passé.</li>
			</ul>
		</div>

		<figure class="chat">
			<div class="chat-lignes">
				<p>&lt;Steve&gt; mia la nuit tombe dans combien ?</p>
				<p class="dit-mia">&lt;MiaCraft&gt; Trois minutes. Prépare ton lit.</p>
				<p class="evenement">Steve a été tué par un zombie</p>
				<p class="dit-mia">&lt;MiaCraft&gt; RIP.</p>
				<p>&lt;Alex&gt; mia j’ai miné combien de diamants ?</p>
				<p class="dit-mia">&lt;MiaCraft&gt; 37. Pas mal.</p>
			</div>
			<figcaption>Exemple dans le chat du jeu</figcaption>
		</figure>
	</div>
</section>


<!-- ─── Prêt à jouer ? (d'avant la refonte) ─── -->
<section class="cta-section">
	<div class="cta-glow" aria-hidden="true"></div>
	<div class="container cta-inner">
		<p class="cta-hint">Un problème ? Demande à Mia : tague <code>@Tilted bot</code> sur le Discord.</p>
		<h2 class="cta-title">Prêt à jouer ?</h2>
		<a href={DISCORD} target="_blank" rel="noopener noreferrer" class="btn-discord large">
			<IconeDiscord taille={22} />
			Rejoindre le Discord
		</a>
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
	font-weight: 700;
	line-height: 1;
	color: var(--soleil);
	font-variant-numeric: tabular-nums;
}

.unite {
	font-size: 0.45em;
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
	gap: 10px;
	width: min(100%, var(--largeur)); /* même colonne que le reste de la page */
	padding: 0 var(--marge);
	margin-inline: auto;
}

.galerie .grande { grid-column: 1 / -1; }

.galerie li { scroll-margin: 5rem 0 1rem; }

.galerie button {
	display: block;
	width: 100%;
	cursor: zoom-in;
	background: var(--sous-bois);
	border-radius: 10px;
	overflow: hidden;
}

.galerie img {
	display: block;
	width: 100%;
	height: auto;
}

.galerie button:hover img { filter: brightness(1.08); }

/* ─── Visionneuse ─── */
.visionneuse {
	width: 100vw;
	height: 100vh;
	height: 100dvh;
	max-width: none;
	max-height: none;
	border: none;
	padding: 0;
	overflow: hidden;
	background: transparent;
	color: var(--sable);
}

.visionneuse::backdrop {
	background: rgb(9, 14, 12);
}

.scene {
	width: 100%;
	height: 100%;
	background: rgb(9, 14, 12);
}

.bande {
	list-style: none;
	display: flex;
	width: 100%;
	height: 100%;
	overflow: auto hidden;
	scroll-snap-type: x mandatory;
	overscroll-behavior: contain;
	scrollbar-width: none;
}

.bande::-webkit-scrollbar { display: none; }

.bande li {
	position: relative;
	flex: 0 0 100%;
	width: 100%;
	height: 100%;
	padding: 3rem 0;
	display: grid;
	place-items: center;
	overflow: hidden;
	scroll-snap-align: start;
	scroll-snap-stop: always;
}

/* toute la place, sans jamais dépasser la définition de la capture ; la version de la page attend dessous */
.bande picture { display: contents; }
.bande source { display: none; } /* sinon il compte comme une ligne et décale l’image */

.bande img {
	aspect-ratio: 3440 / 1440;
	width: min(100vw, (100dvh - 6rem) * 3440 / 1440, 3440px);
	height: auto;
	background-size: 100% 100%;
}

.legende {
	position: absolute;
	left: 0;
	right: 0;
	bottom: 0.75rem;
	text-align: center;
	font-size: 0.9375rem;
	color: var(--sable-2);
}

.legende span { margin-left: 0.75rem; }

.visionneuse button {
	position: absolute;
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

/* Au doigt : on balaie, l'image prend tout l'écran */
@media (pointer: coarse) {
	.visionneuse .nav, .legende { display: none; }

	.bande li { padding: 0; }

	.bande img { width: min(100vw, 100dvh * 3440 / 1440); }

	.fermer { opacity: 0.75; }
}

/* Téléphone tenu droit : le paysage est couché pour remplir l'écran, il suffit de tourner le téléphone.
   La bande défile alors en hauteur, ce qui est le même geste une fois le téléphone tourné. */
@media (pointer: coarse) and (orientation: portrait) and (max-width: 700px) {
	.bande {
		flex-direction: column;
		overflow: hidden auto;
		scroll-snap-type: y mandatory;
	}

	.bande img {
		position: absolute;
		left: 50%;
		top: 50%;
		width: min(100dvh, 100vw * 3440 / 1440);
		max-width: none;
		transform: translate(-50%, -50%) rotate(90deg);
	}
}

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

/* sentier en pointillés qui relie les numéros */
.etape:not(:last-child)::before {
	content: '';
	position: absolute;
	left: calc(1.75rem - 1px);
	top: 4.5rem;
	bottom: 0.75rem;
	width: 2px;
	background: repeating-linear-gradient(to bottom, rgba(232, 168, 58, 0.45) 0 6px, transparent 6px 13px);
}

/* tuiles un peu penchées (Tilted), chacune à sa façon */
.numero {
	width: 3.5rem;
	height: 3.5rem;
	display: grid;
	place-items: center;
	border-radius: 14px;
	background: var(--soleil);
	color: var(--encre);
	box-shadow: 5px 5px 0 rgba(232, 168, 58, 0.22);
	font-size: 1.7rem;
	font-weight: 700;
	line-height: 1;
	rotate: -6deg;
}

.etape:nth-child(2) .numero { rotate: 5deg; }
.etape:nth-child(3) .numero { rotate: -3deg; }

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
.titre-mac {
	margin-top: 2.5rem;
	font-size: 1.25rem;
}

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
	border-radius: 16px;
	overflow: hidden;
}

.instance.recommandee {
	border-color: var(--soleil);
	background: linear-gradient(rgba(232, 168, 58, 0.05), rgba(232, 168, 58, 0.05)), var(--sous-bois);
}

.icone { margin-right: 0.2rem; }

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
	font-weight: 700;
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
	border-radius: 10px;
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

/* ─── Mia ─── */
.mia {
	padding: clamp(3rem, 7vw, 5rem) 0;
	border-top: 1px solid var(--ligne);
}

.mia-grille {
	display: grid;
	grid-template-columns: 1fr 1fr;
	gap: clamp(2rem, 5vw, 4rem);
	align-items: center;
}

.mia h2 {
	font-size: clamp(2rem, 4.5vw, 3.25rem);
}

.mia-intro {
	margin-top: 1rem;
	font-size: 1.125rem;
	max-width: 34rem;
}

.mia-points {
	list-style: none;
	margin-top: 1.5rem;
	display: grid;
	gap: 0.75rem;
	color: var(--sable-2);
	max-width: 34rem;
}

.mia-points li {
	padding-left: 1.4rem;
	position: relative;
}

.mia-points li::before {
	content: '';
	position: absolute;
	left: 0;
	top: 0.55em;
	width: 0.55rem;
	height: 0.55rem;
	border-radius: 3px;
	background: var(--mia);
	rotate: 12deg;
}

.mia-points strong { color: var(--sable); }

.chat {
	rotate: 1.5deg;
}

.chat-lignes {
	padding: 1.25rem 1.4rem;
	border-radius: 16px;
	background: rgba(0, 0, 0, 0.45);
	border: 1px solid var(--ligne);
	font-family: var(--font-mono);
	font-size: 0.9rem;
	line-height: 1.5;
	text-shadow: 2px 2px 0 rgba(0, 0, 0, 0.6);
	display: grid;
	gap: 0.35rem;
}

.dit-mia { color: var(--mia); }

.evenement { color: var(--sable-2); }

.chat figcaption {
	margin-top: 0.75rem;
	font-size: 0.875rem;
	color: var(--sable-2);
	text-align: right;
}

/* ─── Prêt à jouer ? (repris d'avant la refonte) ─── */
.cta-section {
	padding: 10rem 0;
	text-align: center;
	position: relative;
	overflow: hidden;
}

.cta-glow {
	position: absolute;
	top: 50%;
	left: 50%;
	transform: translate(-50%, -50%);
	width: 600px;
	height: 300px;
	background: radial-gradient(ellipse at center, rgba(88,101,242,0.12) 0%, transparent 70%);
	pointer-events: none;
}

.cta-inner {
	position: relative;
	display: flex;
	flex-direction: column;
	align-items: center;
	gap: 1.5rem;
}

.cta-hint {
	font-family: var(--font-mono);
	font-size: 0.78rem;
	color: var(--muted);
	letter-spacing: 0.04em;
}

.cta-hint code {
	color: var(--white-dim);
	background: rgba(255,255,255,0.06);
	padding: 0.1em 0.4em;
	border-radius: 0.2em;
	font-family: var(--font-mono);
}

.cta-title {
	font-size: clamp(2.5rem, 6vw, 5rem);
	margin: 0;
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

	.galerie ul { grid-template-columns: 1fr; padding: 0; gap: 4px; }

	.galerie button { border-radius: 0; }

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
		top: 3.75rem;
	}

	.mia-grille { grid-template-columns: 1fr; }

	.chat { rotate: none; }

	.cta-section { padding: 6rem 0; }

	.instances { gap: 1.25rem; }

	.instance { grid-row: auto; grid-template-rows: none; }
}
</style>
