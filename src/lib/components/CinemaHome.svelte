<script lang="ts">
	import { onMount } from 'svelte';
	import '@fontsource/bebas-neue';
	import '@fontsource/dm-sans/400.css';
	import '@fontsource/dm-sans/500.css';
	import { educationTimeline, experienceTimeline, profile } from '$lib/data/portfolio';
	import { projects } from '$lib/data/projects';
	import IconBrandGithub from '@tabler/icons-svelte/icons/brand-github';
	import IconBrandInstagram from '@tabler/icons-svelte/icons/brand-instagram';
	import IconBrandLinkedin from '@tabler/icons-svelte/icons/brand-linkedin';
	import IconBrandWhatsapp from '@tabler/icons-svelte/icons/brand-whatsapp';
	import IconMail from '@tabler/icons-svelte/icons/mail';
	import IconBrandChrome from '@tabler/icons-svelte/icons/brand-chrome';
	import IconApi from '@tabler/icons-svelte/icons/api';
	import IconBrandCloudflare from '@tabler/icons-svelte/icons/brand-cloudflare';
	import IconBrandDocker from '@tabler/icons-svelte/icons/brand-docker';
	import IconBrandCss3 from '@tabler/icons-svelte/icons/brand-css3';
	import IconBrandFirebase from '@tabler/icons-svelte/icons/brand-firebase';
	import IconBrandFlutter from '@tabler/icons-svelte/icons/brand-flutter';
	import IconBrandHtml5 from '@tabler/icons-svelte/icons/brand-html5';
	import IconBrandJavascript from '@tabler/icons-svelte/icons/brand-javascript';
	import IconBrandMongodb from '@tabler/icons-svelte/icons/brand-mongodb';
	import IconBrandNextjs from '@tabler/icons-svelte/icons/brand-nextjs';
	import IconBrandNodejs from '@tabler/icons-svelte/icons/brand-nodejs';
	import IconBrandPython from '@tabler/icons-svelte/icons/brand-python';
	import IconBrandReact from '@tabler/icons-svelte/icons/brand-react';
	import IconBrandSentry from '@tabler/icons-svelte/icons/brand-sentry';
	import IconBrandTailwind from '@tabler/icons-svelte/icons/brand-tailwind';
	import IconBrandTypescript from '@tabler/icons-svelte/icons/brand-typescript';
	import IconBrandVite from '@tabler/icons-svelte/icons/brand-vite';
	import IconBrandPrisma from '@tabler/icons-svelte/icons/brand-prisma';
	import IconBroadcast from '@tabler/icons-svelte/icons/broadcast';
	import IconChartDots3 from '@tabler/icons-svelte/icons/chart-dots-3';
	import IconCreditCard from '@tabler/icons-svelte/icons/credit-card';
	import IconDeviceMobile from '@tabler/icons-svelte/icons/device-mobile';
	import IconKey from '@tabler/icons-svelte/icons/key';
	import IconLock from '@tabler/icons-svelte/icons/lock';
	import IconRocket from '@tabler/icons-svelte/icons/rocket';
	import IconRoute from '@tabler/icons-svelte/icons/route';
	import IconShieldCheck from '@tabler/icons-svelte/icons/shield-check';
	import IconWind from '@tabler/icons-svelte/icons/wind';
	import type { Component } from 'svelte';

	let settled = $state(false);
	let isMobile = $state(false);
	let navScrolled = $state(false);
	let destination = $state<'home' | 'about' | 'work' | 'skills' | 'contact'>('home');
	let shown = $state<'about' | 'work' | 'skills' | 'contact'>('about');
	let veil = $state<'closed' | 'opening' | 'open' | 'closing'>('closed');
	let reduceMotion = $state(false);
	let timer: ReturnType<typeof setTimeout> | undefined;
	let contactName = $state('');
	let contactEmail = $state('');
	let contactMessage = $state('');

	function settle() {
		settled = true;
	}

	function syncNavSurface(event?: Event) {
		const target = event?.target;
		const panelScroll = target instanceof HTMLElement ? target.scrollTop > 4 : false;
		navScrolled = window.scrollY > 4 || document.documentElement.scrollTop > 4 || panelScroll;
	}

	function plain(value: string) {
		return value.replaceAll('–', '-').replaceAll('—', '-').replaceAll(' · ', ', ');
	}

	const roles = experienceTimeline.map((job) => ({
		title: job.role,
		meta: [plain(job.timeline), job.company, job.location ? plain(job.location) : '']
			.filter(Boolean)
			.join(', '),
		lines: job.details.map(plain),
		ghost: job.company.startsWith('Self')
			? 'Freelance'
			: job.company.startsWith('Heritage')
				? 'HEOSL'
				: job.company.startsWith('Trim')
					? 'Trim'
					: job.company.split(' ')[0]
	}));

	const chapters = [
		{
			id: 'fez-about',
			group: 'Fez' as const,
			label: 'About me',
			portrait: true,
			lines: [
				"My name is Amiteye Favour Ofeoritse. I'm from Delta State, Nigeria. I have a BSc in Management Information Systems from Covenant University. That degree sits between people and systems, and that is still the part of the work I trust most: a person on one side, and something built carefully enough to hold them on the other.",
				'Five years on, I still like the moment an idea becomes something a person can rely on. I work across the screen and the system behind it. The screen is what they meet. The system is why it keeps working on an ordinary afternoon, not only on the day it launches. I stay with a product until both feel steady.',
				'The path has run through web and mobile, and through the quieter work that keeps software trustworthy. I like following a feature from the first sketch of the screen to the states, the data, and the checks underneath. If a flow can confuse someone, I would rather find that while it is still mine to fix.',
				'What I want from the work is simple to say and slow to earn. Clear interfaces. Reliable code. Architecture that does not fight the next change. Secure experiences that do not ask a person to be careful so the product can be careless. I would rather ship less and have it hold, than ship a surface that only looks finished.'
			]
		},
		{
			id: 'experience',
			group: 'Fez' as const,
			label: 'Experience',
			portrait: false,
			lines: [] as string[]
		}
	];

	let selected = $state('fez-about');
	const active = $derived(chapters.find((chapter) => chapter.id === selected) ?? chapters[0]);

	const workCopy: Record<
		string,
		{
			label: string;
			ghost: string;
			title: string;
			lines: string[];
			image: string | null;
			images?: { src: string; alt: string }[];
			href?: string;
			story?: { heading?: string; paragraphs: string[] }[];
		}
	> = {
		'content-creator-marketplace': {
			label: 'Trim',
			ghost: 'Trim',
			title: 'TRIM',
			image: null,
			href: 'https://trim-hq.com',
			images: [
				{ src: '/trim-website.png', alt: 'Trim marketing site' },
				{ src: '/trim-123.png', alt: 'Trim sign in' },
				{ src: '/trim-122.png', alt: 'Trim dashboard' },
				{ src: '/trim-125.png', alt: 'Trim creator list' },
				{ src: '/trim-124.png', alt: 'Trim campaign progress' },
				{ src: '/trim-127.png', alt: 'Trim campaign overview' },
				{ src: '/trim-128.png', alt: 'Trim campaign analytics' }
			],
			lines: [
				'TRIM is a creator marketing platform that brings brands and content creators together to plan campaigns, manage collaborations, track performance, and handle payments from one workspace.',
				'I built and continue to develop the platform, taking it from product architecture to production. It combines campaign management, milestone-based escrow, creator discovery, real-time messaging, advanced analytics, and a marketplace for smaller creator services.'
			],
			story: [
				{
					paragraphs: [
						'Influencer marketing involves a lot of moving parts: finding creators, negotiating deliverables, coordinating content, managing payments, and measuring results. TRIM brings that entire process into one platform, giving brands and creators a shared workspace to manage collaborations from the first brief to the final payout.',
						'I built TRIM as a production marketplace, with the workflows, infrastructure, and financial systems needed to support real campaigns and real users.'
					]
				},
				{
					heading: 'Campaign management',
					paragraphs: [
						'Brands can create campaigns, discover and shortlist creators, review applications, negotiate terms, and establish contracts with clearly defined milestones and deliverables. Creators can manage applications, submit content for approval, communicate with brands, and track their earnings.',
						'Campaign tracking links and social integrations extend the workflow beyond the platform, helping brands understand how their campaigns perform after content goes live.'
					]
				},
				{
					heading: 'Payments and escrow',
					paragraphs: [
						'TRIM integrates Paystack to facilitate campaign funding and creator payments. Brand payments are verified server-side, recorded against wallet transactions, and allocated to campaign escrow. Funds are released as deliverables are approved.',
						'I implemented transaction handling for payment verification, duplicate-payment prevention, failed transactions, scheduled recovery, creator withdrawals, and transaction history. The goal is to make financial operations reliable and auditable.'
					]
				},
				{
					heading: 'Mini-jobs',
					paragraphs: [
						'TRIM also gives creators the ability to hire other creators for specific content-related tasks. Through Mini-jobs, users can commission services such as voiceovers, photography, motion graphics, and story reposts to support their own content and reach.',
						'Creators can equally browse available jobs, take on tasks, and earn from their skills. This creates another layer of collaboration beyond traditional brand campaigns.'
					]
				},
				{
					heading: 'Communication',
					paragraphs: [
						'Brands and creators can communicate within their campaigns through real-time messaging, with notifications keeping both parties informed about important updates. The platform also supports installable PWA experiences, making campaign management accessible across devices.'
					]
				},
				{
					heading: 'Security and infrastructure',
					paragraphs: [
						'Building a marketplace that handles payments and sensitive account information requires more than standard authentication. TRIM includes secure session management, email verification, one-time passwords, two-factor authentication, creator KYC, brand KYB, role-based access, and administrative workflows for disputes and compliance.',
						'The platform also incorporates background processing for campaign deadlines and payment recovery, rate limiting, structured error monitoring, and automated testing.',
						'Next.js, React, TypeScript, Tailwind CSS, MongoDB, Prisma, Paystack, Cloudflare R2, Pusher, Redis, Sentry, PostHog, Vitest, and Playwright.'
					]
				}
			]
		},
		laundrolink: {
			label: 'LaundroLink',
			ghost: 'Laundro',
			title: 'LaundroLink',
			image: null,
			href: 'https://laundrolinkapp.com',
			images: [
				{ src: '/laundro-splash.jpg', alt: 'LaundroLink splash screen' },
				{ src: '/laundro-welcome-1.jpg', alt: 'LaundroLink rider welcome' },
				{ src: '/laundro-welcome-2.jpg', alt: 'LaundroLink customer welcome' },
				{ src: '/laundro-welcome-3.jpg', alt: 'LaundroLink laundry partner welcome' },
				{ src: '/laundro-login.jpg', alt: 'LaundroLink role choice for customer, partner, or rider' },
				{ src: '/laundro-order.jpg', alt: 'LaundroLink order details' },
				{ src: '/laundro-partner.jpg', alt: 'LaundroLink partner home' }
			],
			lines: [
				'LaundroLink connects customers, laundry businesses, and delivery riders through a unified laundry pickup and delivery experience.',
				'I contributed to the React Native mobile applications, building user-facing workflows for customers, laundry partners, and riders, with API integration, authentication, order management, and real-time status updates.'
			],
			story: [
				{
					paragraphs: [
						'LaundroLink simplifies the process of getting laundry done by connecting three essential participants in one ecosystem: customers who need laundry services, businesses that process orders, and riders responsible for collection and delivery.',
						'I worked with the development team on the mobile frontend, helping translate product requirements into functional experiences across all three user applications.'
					]
				},
				{
					heading: 'Customer experience',
					paragraphs: [
						'Customers can discover laundry providers, browse available services and pricing, build an order, schedule pickups, and follow the progress of their laundry. The experience brings ordering, payments, pickup coordination, and delivery tracking into a single workflow.'
					]
				},
				{
					heading: 'Laundry partner experience',
					paragraphs: [
						'Laundry businesses have dedicated workflows for managing incoming orders, accepting or declining requests, updating processing stages, and preparing completed orders for delivery. The application also provides access to business onboarding, verification, and wallet features.'
					]
				},
				{
					heading: 'Rider experience',
					paragraphs: [
						'The rider application handles availability, pickup assignments, delivery workflows, and order handoffs. Delivery confirmation is supported through PIN verification, helping ensure that orders reach the intended customer.'
					]
				},
				{
					heading: 'Mobile architecture',
					paragraphs: [
						'I worked with Expo and React Native, integrating the mobile applications with the product API. Shared concerns include role-based navigation, secure session persistence, token refresh, document uploads, location services, maps, and push notifications.',
						'The applications use TanStack Query for server-state management, Zustand for application state, and React Native Secure Store for session persistence.',
						'React Native, Expo, TypeScript, Expo Router, NativeWind, TanStack Query, Zustand, Axios, Zod, React Native Maps, Expo Notifications, and Expo Secure Store.'
					]
				}
			]
		},
		'visual-query-builder': {
			label: 'Query',
			ghost: 'Query',
			title: 'Visual Query Builder',
			image: null,
			href: 'https://github.com/ofeoritse-amiteye/visual-query-builder',
			images: [
				{ src: '/visuaul-q-1.png', alt: 'Visual Query Builder with a SQL preview' },
				{ src: '/visual-q-1.png', alt: 'Visual Query Builder with a Mongo preview' },
				{ src: '/visual-q-2.png', alt: 'Visual Query Builder with a GraphQL preview' }
			],
			lines: [
				'A visual query construction tool that transforms complex data filtering logic into structured queries across SQL, MongoDB, and GraphQL.',
				'It supports nested condition groups, drag-and-drop organisation, and live query previews, making complex query logic easier to build, inspect, and execute without manually writing every expression.'
			],
			story: [
				{
					paragraphs: [
						'Writing complex queries can become difficult as filtering requirements grow, particularly when multiple conditions and nested logical groups are involved. The Visual Query Builder explores a more intuitive approach: allowing users to construct query logic visually while generating the corresponding query representation.',
						'Rather than treating a query as a flat collection of conditions, the builder represents it as a structured tree that preserves relationships between nested groups.'
					]
				},
				{
					heading: 'Visual query construction',
					paragraphs: [
						'Users can create conditions, combine them into logical groups, nest groups within one another, and rearrange the structure through drag-and-drop interactions. The resulting interface makes it easier to understand how individual conditions relate to the overall query.'
					]
				},
				{
					heading: 'Multiple query representations',
					paragraphs: [
						'The same underlying query structure can be represented as SQL, MongoDB, or GraphQL. This allows users to work with familiar visual controls while inspecting the generated output for their chosen query format.',
						'A structured query representation, recursive condition groups, interactive drag-and-drop controls, and live query previews form the foundation of the application.'
					]
				}
			]
		},
		'whisper-secure-messaging': {
			label: 'Whisper',
			ghost: 'Whisper',
			title: 'Whisper',
			image: '/whisper.png',
			href: 'https://github.com/ofeoritse-amiteye/Whisper',
			lines: [
				'WhisperBox is an end-to-end encrypted messaging web app. The server only ever sees ciphertext.',
				'The React and TypeScript client uses the Web Crypto API to generate an RSA key pair, lock the private key with a password, and exchange messages with hybrid encryption.'
			],
			story: [
				{
					paragraphs: [
						'WhisperBox encrypts conversations in the browser before they leave the device. The server at whisperbox.koyeb.app stores and forwards ciphertext. It never receives a readable message.',
						'I built the client in React and TypeScript so key generation, key wrapping, and message encryption all happen on the machine of the person writing.'
					]
				},
				{
					heading: 'Keys',
					paragraphs: [
						'The client generates an RSA key pair with the Web Crypto API. The PKCS#8 private key is protected by a password-derived AES-GCM envelope. Older accounts can still unwrap that key with AES-KW.',
						'The password only unlocks the private key. It is not the key the messages are encrypted with.'
					]
				},
				{
					heading: 'Hybrid encryption',
					paragraphs: [
						'Each message uses hybrid encryption. AES-GCM encrypts the message body, and RSA-OAEP protects the message key for the recipient. What leaves the browser is ciphertext.',
						'React, TypeScript, and the Web Crypto API, with AES-GCM, RSA-OAEP, and AES-KW.'
					]
				}
			]
		},
		'glance-ai-browser-extension': {
			label: 'Glance',
			ghost: 'Glance',
			title: 'Glance',
			image: null,
			href: 'https://github.com/ofeoritse-amiteye/Glance',
			images: [
				{ src: '/glance-popup.png', alt: 'Glance summarizing a page from its popup' }
			],
			lines: [
				'Glance is a Chrome extension that reads the page you are on and returns an AI summary with key points, insights, and an estimated reading time.',
				'It is vanilla HTML, CSS, and JavaScript on Manifest V3. A small backend holds the model key, so the extension never ships it.'
			],
			story: [
				{
					paragraphs: [
						'Glance reads the main content of the current page, sends that text to a small backend, and shows a summary you can copy as plain text. You can also highlight the extracted keywords on the page.',
						'Load the folder in Chrome Developer mode and it runs. There is no React app and no bundler.'
					]
				},
				{
					heading: 'What it reads',
					paragraphs: [
						'A content script pulls readable article-style text. It looks for an article element, a main region, or a dense cluster of paragraphs, and leaves navigation and scripts behind. Only that text is sent on.'
					]
				},
				{
					heading: 'The summary',
					paragraphs: [
						'The result comes back structured: a summary, bullets, insights, a reading time, and a sentiment. You can ask for a full summary, three bullets, or an ELI5. The popup is a glass-style panel, frosted cards on a dark backdrop.',
						'Summaries are cached per URL and mode in chrome.storage.local for one hour, so the same page is not sent again while that cache is fresh.'
					]
				},
				{
					heading: 'How a request moves',
					paragraphs: [
						'The popup asks the content script for the extracted text. The service worker then POSTs the content, title, and mode to the proxy URL in config.js. A Node server attaches the Groq key, calls Groq, normalizes the JSON, and returns it. The worker caches that response and the popup renders it as text, not raw HTML.',
						'The Groq key stays on the server. It is not in the extension and not in the repo. Chrome with Manifest V3, Node.js 18 or newer for the proxy, and a server-side Groq key are what it needs to run.'
					]
				}
			]
		},
		'student-assistant-app': {
			label: 'iCampus',
			ghost: 'iCampus',
			title: 'iCampus',
			image: null,
			href: 'https://github.com/ofeoritse-amiteye/Icampus-Reactnative',
			images: [
				{ src: '/icampus.png', alt: 'Icampus home' },
				{ src: '/icampus-1.png', alt: 'Icampus campus map' },
				{ src: '/icampus-2.png', alt: 'Icampus academic calendar' },
				{ src: '/icampus-3.png', alt: 'Icampus task list' },
				{ src: '/icampus-4.png', alt: 'Icampus study tips' },
				{ src: '/icampus-5.png', alt: 'Icampus GPA calculator' }
			],
			lines: [
				'iCampus is a student companion application developed for Covenant University, bringing essential academic and campus resources into one mobile experience.',
				'It combines timetables, task management, campus navigation, academic calendars, study resources, cafeteria updates, and GPA calculation, with local data persistence to keep essential features accessible offline.'
			],
			story: [
				{
					paragraphs: [
						'University life involves constantly switching between schedules, academic tasks, campus information, and personal planning tools. iCampus was designed to bring these everyday student needs together in one application, making important information easier to access and manage.',
						'The application was developed as my university project, with an emphasis on combining useful functionality into a single, accessible mobile experience.'
					]
				},
				{
					heading: 'Academic organisation',
					paragraphs: [
						'Students can manage their timetables, keep track of academic tasks, access calendar information, and use built-in study resources. The home screen provides a central overview of the day, reducing the need to navigate between separate tools.'
					]
				},
				{
					heading: 'Campus resources',
					paragraphs: [
						'The application includes campus navigation, cafeteria information, and other university-related resources, making it easier for students to access useful information throughout the day.'
					]
				},
				{
					heading: 'Offline-first',
					paragraphs: [
						'Essential information such as timetables, tasks, and campus map data is persisted locally and synchronised with Firebase when connectivity is available. This allows students to continue accessing previously saved information even when internet connectivity is unreliable.',
						'Local notifications support reminders, while the GPA calculator performs its calculations directly on the device.',
						'React Native, Expo, and Firebase.'
					]
				}
			]
		}
	};

	const works = projects.flatMap((project) => {
		const copy = workCopy[project.slug];
		if (!copy) return [];
		const site = project.liveUrl.includes('github.com') ? '' : project.liveUrl;
		return [
			{
				id: project.slug,
				label: copy.label,
				ghost: copy.ghost,
				title: copy.title,
				meta: `${plain(project.year)}, ${project.role}`,
				lines: copy.lines,
				story: copy.story ?? [],
				image: copy.image,
				images: copy.images ?? [],
				href: copy.href || site || project.repoUrl,
				hrefLabel: (copy.href || site)
					? (copy.href || site).replace(/^https?:\/\//, '').replace(/\/$/, '')
					: 'GitHub'
			}
		];
	});

	let picked = $state(works[0]?.id ?? '');
	const currentWork = $derived(works.find((work) => work.id === picked) ?? works[0]);
	let enlarged = $state<{ src: string; alt: string } | null>(null);
	let focused = $state<string | null>(null);
	let reelEl = $state<HTMLDivElement | null>(null);
	let reelPaused = false;
	let reelDragging = false;
	let reelHolding = false;
	let reelOffset = 0;
	let reelHalf = 0;
	let reelMoved = 0;
	let reelTrack: HTMLElement | null = null;

	const reelItems = $derived(isMobile || reduceMotion ? works : [...works, ...works]);

	function paintReel() {
		if (!reelTrack || reelHalf <= 0) return;
		while (reelOffset > 0) reelOffset -= reelHalf;
		while (reelOffset <= -reelHalf) reelOffset += reelHalf;
		reelTrack.style.transform = `translate3d(${reelOffset}px, 0, 0)`;
	}

	function openProject(id: string) {
		picked = id;
		enlarged = null;
		focused = id;
	}

	function closeProject() {
		focused = null;
		enlarged = null;
	}

	function onCardClick(event: MouseEvent, id: string) {
		if (!isMobile && reelMoved > 8) {
			event.preventDefault();
			event.stopPropagation();
			return;
		}
		openProject(id);
	}

	function onReelDown(event: PointerEvent) {
		if (event.button !== 0) return;
		if ((event.target as HTMLElement | null)?.closest('a')) return;
		const node = event.currentTarget as HTMLElement;
		event.preventDefault();
		reelHolding = true;
		reelDragging = false;
		reelPaused = true;
		reelMoved = 0;
		node.dataset.x = String(event.clientX);
		node.dataset.sx = String(event.clientX);
		node.dataset.sy = String(event.clientY);
		node.dataset.pid = String(event.pointerId);
		node.setPointerCapture(event.pointerId);
	}

	function onReelMove(event: PointerEvent) {
		const node = event.currentTarget as HTMLElement;
		if (!reelHolding || node.dataset.pid !== String(event.pointerId)) return;
		const dist = Math.hypot(
			event.clientX - Number(node.dataset.sx),
			event.clientY - Number(node.dataset.sy)
		);
		if (dist < 8) return;
		reelDragging = true;
		reelMoved = dist;
		const last = Number(node.dataset.x);
		node.dataset.x = String(event.clientX);
		reelOffset += event.clientX - last;
		paintReel();
	}

	function onReelUp(event: PointerEvent) {
		const node = event.currentTarget as HTMLElement;
		if (node.dataset.pid !== String(event.pointerId)) return;
		const dragged = reelMoved > 8;
		reelHolding = false;
		reelDragging = false;
		delete node.dataset.pid;
		if (node.hasPointerCapture(event.pointerId)) node.releasePointerCapture(event.pointerId);
		if (!dragged) {
			const hit = document.elementFromPoint(event.clientX, event.clientY);
			if (!hit?.closest('a')) {
				const id = hit?.closest<HTMLElement>('.card')?.dataset.id;
				if (id) openProject(id);
			}
		}
		reelPaused = false;
	}

	$effect(() => {
		if (reduceMotion || shown !== 'work' || focused) return;
		const mobile = isMobile;
		const node = reelEl;
		if (!node) return;
		const track = node.querySelector<HTMLElement>('.reel-track');
		if (!track) return;
		reelTrack = track;

		const measure = () => {
			if (mobile) {
				reelHalf = 0;
				reelOffset = 0;
				track.style.removeProperty('transform');
				return;
			}
			reelHalf = track.scrollWidth / 2;
			if (reelHalf > 0 && reelOffset === 0) reelOffset = -reelHalf * 0.2;
			paintReel();
		};
		measure();
		const observer = new ResizeObserver(measure);
		observer.observe(track);

		let frame = 0;
		let last = performance.now();
		const step = (now: number) => {
			const dt = Math.min(34, now - last);
			last = now;
			if (!reelPaused && !reelDragging && reelHalf > 0) {
				reelOffset -= dt * 0.045;
				paintReel();
			}
			frame = requestAnimationFrame(step);
		};
		if (!mobile) frame = requestAnimationFrame(step);

		const onWheel = (event: WheelEvent) => {
			event.preventDefault();
			const delta = Math.abs(event.deltaX) > Math.abs(event.deltaY) ? event.deltaX : event.deltaY;
			reelOffset -= delta;
			paintReel();
		};
		if (!mobile) node.addEventListener('wheel', onWheel, { passive: false });

		return () => {
			cancelAnimationFrame(frame);
			observer.disconnect();
			if (!mobile) node.removeEventListener('wheel', onWheel);
			if (reelTrack === track) reelTrack = null;
		};
	});

	function go(next: 'home' | 'about' | 'work' | 'skills' | 'contact') {
		if (next !== 'work') focused = null;
		if (next === destination && veil !== 'closing') return;
		clearTimeout(timer);
		if (next !== 'home') shown = next;
		const open = destination !== 'home' && (veil === 'open' || veil === 'opening');
		if (reduceMotion) {
			destination = next;
			veil = next === 'home' ? 'closed' : 'open';
			return;
		}
		destination = next;
		if (next !== 'home') {
			if (open) {
				veil = 'open';
				return;
			}
			veil = 'opening';
			timer = setTimeout(() => {
				veil = 'open';
			}, 760);
			return;
		}
		veil = 'closing';
		timer = setTimeout(() => {
			veil = 'closed';
		}, 560);
	}

	onMount(() => {
		reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
		const mobileViewport = window.matchMedia('(max-width: 900px)');
		isMobile = mobileViewport.matches;
		const syncViewport = (event: MediaQueryListEvent) => (isMobile = event.matches);
		mobileViewport.addEventListener('change', syncViewport);
		document.addEventListener('scroll', syncNavSurface, true);
		if (reduceMotion) settle();
		const initialSection = window.location.hash.slice(1);
		if (initialSection === 'skills' || initialSection === 'contact') go(initialSection);

		function onKey(event: KeyboardEvent) {
			if (event.key !== 'Escape') return;
			if (enlarged) {
				enlarged = null;
				return;
			}
			if (focused) {
				closeProject();
				return;
			}
			if (!settled) {
				settle();
				return;
			}
			if (destination !== 'home') go('home');
		}

		window.addEventListener('keydown', onKey);
		return () => {
			clearTimeout(timer);
			window.removeEventListener('keydown', onKey);
			mobileViewport.removeEventListener('change', syncViewport);
			document.removeEventListener('scroll', syncNavSurface, true);
		};
	});

	function onMarkClick(event: MouseEvent) {
		event.preventDefault();
		if (!settled) {
			settle();
			return;
		}
		go('home');
	}

	function onAboutClick(event: MouseEvent) {
		event.preventDefault();
		if (!settled) settle();
		go('about');
	}

	function onWorkClick(event: MouseEvent) {
		event.preventDefault();
		if (!settled) settle();
		if (destination === 'work') {
			closeProject();
			return;
		}
		go('work');
	}

	function onSkillsClick(event: MouseEvent) {
		event.preventDefault();
		if (!settled) settle();
		go('skills');
	}

	function onContactClick(event: MouseEvent) {
		event.preventDefault();
		if (!settled) settle();
		go('contact');
	}

	function sendContact(event: SubmitEvent) {
		event.preventDefault();
		const subject = encodeURIComponent(`Portfolio inquiry from ${contactName.trim() || 'a new contact'}`);
		const body = encodeURIComponent(`${contactMessage.trim()}\n\nReply to: ${contactEmail.trim()}`);
		window.location.href = `mailto:${profile.email}?subject=${subject}&body=${body}`;
	}

	const skillBoard: {
		title: string;
		note: string;
		items: { name: string; color: string; ink: string; icon: Component; mark?: string; plate?: boolean; chip?: boolean }[];
	}[] = [
		{
			title: 'Interface',
			note: 'What the screen is built from.',
			items: [
				{ name: 'React', color: '#61DAFB', ink: '#111111', icon: IconBrandReact, mark: '/skills/react-logo.png', plate: true },
				{ name: 'Next.js', color: '#f4f4f4', ink: '#111111', icon: IconBrandNextjs, mark: '/skills/next-logo.png' },
				{ name: 'TypeScript', color: '#3178C6', ink: '#ffffff', icon: IconBrandTypescript, mark: '/skills/typescript.png' },
				{ name: 'JavaScript', color: '#F7DF1E', ink: '#111111', icon: IconBrandJavascript, mark: '/skills/javascript.png' },
				{ name: 'Tailwind CSS', color: '#06B6D4', ink: '#111111', icon: IconBrandTailwind, mark: '/skills/tailwind.png', plate: true },
				{ name: 'HTML', color: '#E34F26', ink: '#ffffff', icon: IconBrandHtml5, mark: '/skills/html.png' },
				{ name: 'CSS', color: '#1572B6', ink: '#ffffff', icon: IconBrandCss3, mark: '/skills/css.png' }
			]
		},
		{
			title: 'Mobile',
			note: 'The same craft, carried onto a phone.',
			items: [
				{ name: 'React Native', color: '#61DAFB', ink: '#111111', icon: IconDeviceMobile, mark: '/skills/react-logo.png', plate: true },
				{ name: 'Flutter', color: '#02569B', ink: '#ffffff', icon: IconBrandFlutter, mark: '/skills/flutter-logo.png' },
				{ name: 'Expo', color: '#f4f4f4', ink: '#111111', icon: IconRocket, mark: '/skills/expo.png' },
				{ name: 'Expo Router', color: '#111111', ink: '#f4f4f4', icon: IconRoute, mark: '/skills/expo.png', chip: true },
				{ name: 'NativeWind', color: '#06B6D4', ink: '#111111', icon: IconWind, mark: '/skills/tailwind.png', plate: true }
			]
		},
		{
			title: 'Data',
			note: 'Where the screen reads from, and the state it keeps.',
			items: [
				{ name: 'MongoDB', color: '#47A248', ink: '#ffffff', icon: IconBrandMongodb, mark: '/skills/mongodb.png', plate: true },
				{ name: 'Prisma', color: '#16A394', ink: '#ffffff', icon: IconBrandPrisma, mark: '/skills/prisma.png' },
				{ name: 'Firebase', color: '#FFCA28', ink: '#111111', icon: IconBrandFirebase, mark: '/skills/firebase.png' },
				{ name: 'Zustand', color: '#C4A484', ink: '#111111', icon: IconChartDots3 },
				{ name: 'TanStack Query', color: '#FF4154', ink: '#ffffff', icon: IconApi, mark: '/skills/tanstack.png', plate: true },
				{ name: 'Zod', color: '#3E67B1', ink: '#ffffff', icon: IconShieldCheck }
			]
		},
		{
			title: 'Payments',
			note: 'Money, verification, and sign-in.',
			items: [
				{ name: 'Paystack', color: '#00C3F7', ink: '#111111', icon: IconCreditCard, mark: '/skills/flutterwave.png', plate: true },
				{ name: 'Flutterwave', color: '#F5A623', ink: '#111111', icon: IconCreditCard, mark: '/skills/paystack.png' },
				{ name: 'JWT', color: '#F5A524', ink: '#111111', icon: IconKey, mark: '/skills/jwt-logo.png', plate: true },
				{ name: 'OTP', color: '#C084FC', ink: '#111111', icon: IconLock },
				{ name: 'OAuth', color: '#4285F4', ink: '#ffffff', icon: IconShieldCheck }
			]
		},
		{
			title: 'Systems',
			note: 'What stays up after the screen ships.',
			items: [
				{ name: 'Node.js', color: '#3C873A', ink: '#ffffff', icon: IconBrandNodejs, mark: '/skills/node.png', plate: true },
				{ name: 'Python', color: '#3776AB', ink: '#ffffff', icon: IconBrandPython, mark: '/skills/python.png', plate: true },
				{ name: 'Chrome MV3', color: '#4285F4', ink: '#ffffff', icon: IconBrandChrome },
				{ name: 'Web Crypto', color: '#8B7CFF', ink: '#ffffff', icon: IconLock },
				{ name: 'Groq', color: '#F55036', ink: '#ffffff', icon: IconRocket },
				{ name: 'Cloudflare', color: '#F6821F', ink: '#111111', icon: IconBrandCloudflare, mark: '/skills/cloudflare.png', plate: true },
				{ name: 'Docker', color: '#2496ED', ink: '#ffffff', icon: IconBrandDocker, mark: '/skills/docker.png', plate: true },
				{ name: 'Pusher', color: '#C44DFF', ink: '#ffffff', icon: IconBroadcast, mark: '/skills/pusher.png' },
				{ name: 'Sentry', color: '#8D7BFF', ink: '#ffffff', icon: IconBrandSentry, mark: '/skills/sentry.png' },
				{ name: 'PostHog', color: '#F54E00', ink: '#ffffff', icon: IconChartDots3, mark: '/skills/posthog-logo.png', plate: true },
				{ name: 'Vite', color: '#BD34FE', ink: '#ffffff', icon: IconBrandVite, mark: '/skills/vite-logo.png' }
			]
		}
	];

	function pillLoop<T>(items: T[]) {
		const times = Math.max(2, Math.ceil(10 / items.length));
		return Array.from({ length: times }, () => items).flat();
	}
</script>

<section class="cinema-home" class:settled class:is-open={destination !== 'home'} aria-label="Home">
	<div class="grain" aria-hidden="true"></div>

	<div class="mark">
		<a
			href="/"
			class:title={destination !== 'home'}
			class:is-scrolled={navScrolled && destination !== 'home'}
			aria-label={destination === 'work'
				? 'Work'
				: destination === 'about'
					? 'About me'
					: destination === 'skills'
						? 'Skills'
						: destination === 'contact'
							? 'Contact'
						: 'Fez, home'}
			onclick={onMarkClick}
		>
			{#key destination}
				<span class="word" class:morph={settled}>
					{#if destination === 'home'}
						<span>F</span><span>e</span><span>z</span>
					{:else if destination === 'work'}
						Work
					{:else if destination === 'skills'}
						Skills
					{:else if destination === 'contact'}
						Contact
					{:else}
						About me
					{/if}
				</span>
			{/key}
		</a>
	</div>

	<div class="stage" inert={destination !== 'home'}>
		<div class="about" id="about">
			<p>
				<strong>{profile.name}</strong>
				Five years+ of turning dreamt ideas into real world production ready applications with clean interfaces, reliable code, thoughful architecture & secure experiences. From first design to launch.
			</p>
			<ul class="socials">
				<li>
					<a href={profile.githubUrl} target="_blank" rel="noreferrer">
						<IconBrandGithub size={34} stroke={1.5} aria-hidden="true" />
						<span class="sr">GitHub</span>
					</a>
				</li>
				<li>
					<a href={profile.linkedinUrl} target="_blank" rel="noreferrer">
						<IconBrandLinkedin size={34} stroke={1.5} aria-hidden="true" />
						<span class="sr">LinkedIn</span>
					</a>
				</li>
				<li>
					<a href={profile.instagramUrl} target="_blank" rel="noreferrer">
						<IconBrandInstagram size={34} stroke={1.5} aria-hidden="true" />
						<span class="sr">Instagram</span>
					</a>
				</li>
				<li>
					<a href="mailto:{profile.email}">
						<IconMail size={34} stroke={1.5} aria-hidden="true" />
						<span class="sr">Email</span>
					</a>
				</li>
				<li>
					<a href={profile.whatsAppUrl} target="_blank" rel="noreferrer">
						<IconBrandWhatsapp size={34} stroke={1.5} aria-hidden="true" />
						<span class="sr">WhatsApp</span>
					</a>
				</li>
			</ul>
		</div>

		<div class="poster">
			<h1>
				<span class="line back">Where Ideas</span>
				<span class="line front">Comes to life</span>
			</h1>
			<div class="figure">
				<img
					class="echo"
					src="/portraits/fez-back.png"
					alt=""
					width="262"
					height="752"
				/>
				<img
					class="subject"
					src="/portraits/fez-front.png"
					alt="Portrait of {profile.shortName}"
					width="260"
					height="751"
					fetchpriority="high"
				/>
			</div>
		</div>
	</div>

	<nav class="rail" class:is-scrolled={navScrolled} aria-label="Primary">
		<a href="/" aria-current={destination === 'home' ? 'page' : undefined} onclick={onMarkClick}>Fez</a>
		<a href="#about" aria-current={destination === 'about' ? 'page' : undefined} onclick={onAboutClick}>About me</a>
		<a href="#work" aria-current={destination === 'work' ? 'page' : undefined} onclick={onWorkClick}>My work</a>
		<a href="#skills" aria-current={destination === 'skills' ? 'page' : undefined} onclick={onSkillsClick}>Skills</a>
		<a href="#contact" aria-current={destination === 'contact' ? 'page' : undefined} onclick={onContactClick}>Contact</a>
	</nav>

	{#if veil !== 'closed'}
		<div class="veil" class:shut={veil === 'closing'}>
			{#if shown === 'work' && currentWork}
				<article class="about-page work-page" class:is-reading={focused !== null} aria-label="Work">
					<div class="work-stage">
					<div
						class="reel"
						bind:this={reelEl}
						onpointerenter={() => {
							if (!isMobile) reelPaused = true;
						}}
						onpointerleave={() => {
							if (!isMobile && !reelHolding) reelPaused = false;
						}}
						onpointerdown={isMobile ? undefined : onReelDown}
						onpointermove={isMobile ? undefined : onReelMove}
						onpointerup={isMobile ? undefined : onReelUp}
						onpointercancel={isMobile ? undefined : onReelUp}
					>
						<div class="reel-track">
							{#each reelItems as work, index (work.id + '-' + index)}
								<div
									class="card"
					class:is-trim={work.id === 'content-creator-marketplace'}
									class:is-phones={work.id === 'laundrolink' || work.id === 'student-assistant-app'}
									data-id={work.id}
									aria-hidden={index >= works.length}
								>
									<button
										type="button"
										class="card-open"
										aria-label={`Open ${work.label}`}
										tabindex={index >= works.length ? -1 : 0}
										onclick={(event) => onCardClick(event, work.id)}
									></button>
									<span class="card-head">
										<span class="card-copy">
											<span class="card-kicker">{work.meta}</span>
											<span class="card-name">{work.label}</span>
											<span class="card-line">{work.lines[0]}</span>
											<a
												class="card-link"
												href={work.href}
												target="_blank"
												rel="noreferrer"
												tabindex={index >= works.length ? -1 : 0}
											>
												{work.hrefLabel}
											</a>
										</span>
										<span class="card-index" aria-hidden="true">
											{String((index % works.length) + 1).padStart(2, '0')}
										</span>
									</span>
									{#if work.images.length || work.image}
										<span class="card-shot">
											{#each work.images.length ? work.images.slice(0, 2) : [{ src: work.image }] as shot}
												<img src={shot.src} alt="" />
											{/each}
										</span>
									{/if}
								</div>
							{/each}
							<p class="mobile-reel-end">END OF WORK <span>· {works.length} PROJECTS</span></p>
						</div>
					</div>
					{#if focused !== null && currentWork}
						<div class="dossier">
							<button type="button" class="reel-back" onclick={closeProject}>
								<span aria-hidden="true">←</span>
								Back
							</button>
							<div class="frame">
						{#key currentWork.id}
							<div
								class="swap piece"
								class:has-still={Boolean(currentWork.image || currentWork.images.length)}
								class:has-story={currentWork.story.length > 0}
							>
								<p class="ghost" aria-hidden="true">{currentWork.ghost}</p>
								<div class="detail piece-copy">
									<p class="when">{currentWork.meta}</p>
									<h3>{currentWork.title}</h3>
									{#each currentWork.lines as line}
										<p>{line}</p>
									{/each}
									<a class="visit" href={currentWork.href} target="_blank" rel="noreferrer">
										{currentWork.hrefLabel}
									</a>
								</div>
								{#if currentWork.images.length}
									<div class="stills">
										{#each currentWork.images as shot}
											<button
												type="button"
												class="shot"
												aria-label={shot.alt}
												onclick={() => (enlarged = shot)}
											>
												<img class="still" src={shot.src} alt="" />
											</button>
										{/each}
									</div>
								{:else if currentWork.image}
									<button
										type="button"
										class="shot"
										aria-label={currentWork.title}
										onclick={() =>
											(enlarged = { src: currentWork.image ?? '', alt: currentWork.title })}
									>
										<img class="still" src={currentWork.image} alt="" />
									</button>
								{/if}
								{#if currentWork.story.length}
									<div class="case">
										{#each currentWork.story as block}
											<section>
												{#if block.heading}
													<h4>{block.heading}</h4>
												{/if}
												{#each block.paragraphs as paragraph}
													<p>{paragraph}</p>
												{/each}
											</section>
										{/each}
									</div>
								{/if}
							</div>
						{/key}
							</div>
						</div>
					{/if}
					</div>
				</article>
			{:else if shown === 'skills'}
				<article class="about-page skills-page" aria-label="Skills">
					<div class="skill-carousels" aria-hidden="true">
						{#each [0, 1] as band}
							{#each skillBoard as group, index}
								<div class="pill-lane" class:is-forward={(band * skillBoard.length + index) % 2 === 0}>
									<div class="pill-track" style:--pill-duration={`${38 + ((band * skillBoard.length + index) % 5) * 8}s`}>
										{#each [0, 1] as copy (`${band}-${index}-${copy}`)}
											<span class="pill-run">
												{#each pillLoop(group.items) as item, pillIndex (`${band}-${index}-${copy}-${pillIndex}`)}
													<span class="pill" style:--skill={item.color} style:--ink={item.ink}>
														{#if item.mark}
															<img src={item.mark} alt="" class:is-plate={item.plate} class:is-chip={item.chip} />
														{:else}
															<item.icon size={30} stroke={1.75} />
														{/if}
														{item.name}
													</span>
												{/each}
											</span>
										{/each}
									</div>
								</div>
							{/each}
						{/each}
					</div>
					<div class="skills-shade" aria-hidden="true"></div>
					<div class="skills-board">
						<div class="skills-read">
						<ol class="skill-rows">
							{#each skillBoard as group, index}
								<li class="skill-row">
									<span class="skill-no" aria-hidden="true">{String(index + 1).padStart(2, '0')}</span>
									<div>
										<h3>{group.title}</h3>
										<p class="skill-note">{group.note}</p>
										<ul class="skill-tools">
											{#each group.items as item}
												<li>
													{#if item.mark}
														<img
															src={item.mark}
															alt=""
															class:is-light={item.name === 'Next.js' || item.name === 'Expo' || item.name === 'Expo Router' || item.name === 'Prisma' || item.name === 'Pusher' || item.name === 'Sentry'}
														/>
													{:else}
														<item.icon size={18} stroke={1.5} aria-hidden="true" />
													{/if}
													{item.name}
												</li>
											{/each}
										</ul>
									</div>
								</li>
							{/each}
						</ol>
						</div>
					</div>
				</article>
			{:else if shown === 'contact'}
				<article class="about-page contact-page" aria-label="Contact">
					<div class="contact-copy">
						<h1>Have a good<br />one in mind<span>?</span></h1>
						<p class="contact-intro">{profile.availability} Tell me what you’re working on and where you need a hand.</p>
						<a class="contact-email" href="mailto:{profile.email}">{profile.email}<span aria-hidden="true">↗</span></a>
						<div class="contact-socials">
							<a href={profile.whatsAppUrl} target="_blank" rel="noreferrer">WhatsApp <span>↗</span></a>
							<a href={profile.linkedinUrl} target="_blank" rel="noreferrer">LinkedIn <span>↗</span></a>
							<a href={profile.githubUrl} target="_blank" rel="noreferrer">GitHub <span>↗</span></a>
						</div>
					</div>
					<form class="contact-form" onsubmit={sendContact}>
						<p class="form-label">A LITTLE CONTEXT GOES A LONG WAY</p>
						<label>Your name<input required autocomplete="name" bind:value={contactName} placeholder="Name" /></label>
						<label>Email address<input required type="email" autocomplete="email" bind:value={contactEmail} placeholder="you@example.com" /></label>
						<label>What are you thinking?<textarea required minlength="12" rows="4" bind:value={contactMessage} placeholder="A few words about the project, role, or idea…"></textarea></label>
						<button type="submit">Send a note <span aria-hidden="true">↗</span></button>
						<p class="form-note">Opens a pre-filled email in your mail app.</p>
					</form>
				</article>
			{:else}
			<article class="about-page" aria-label="About">
				<div class="story">
					<div class="index" aria-label="Fez">
						<p>Fez</p>
						{#each chapters as chapter}
							<button
								type="button"
								id={chapter.id}
								aria-pressed={chapter.id === selected}
								onclick={() => (selected = chapter.id)}
							>
								{chapter.label}
							</button>
						{/each}
					</div>
				</div>

				<div class="frame">
					{#key active.id}
						{#if active.portrait}
							<div class="swap">
								<p class="ghost" aria-hidden="true">Fez</p>
								<div class="detail is-bio">
									<div class="bio">
										{#each active.lines as line}
											<p>{line}</p>
										{/each}
										<div class="study">
											<p class="study-title">Education</p>
											<div class="credential">
												<p class="study-degree">{educationTimeline[0].degree}</p>
												<p class="when">
													{plain(educationTimeline[0].timeline)}, {educationTimeline[0].school}
												</p>
												<p class="study-note">
													Database Management, software development in Python, Java, C, and C#, Data Analytics, Business Process Management, IT Strategy and Governance, and Project Management.
												</p>
											</div>
											<div class="credential">
												<p class="study-degree">SSCE (Senior School Certificate Examination)</p>
												<p class="when">
													{plain(educationTimeline[1].timeline)}, {educationTimeline[1].school}
												</p>
											</div>
										</div>
									</div>
									<img
										class="bio-portrait"
										src="/portraits/fez-front.png"
										alt="Black and white portrait of {profile.name}"
										width="260"
										height="751"
									/>
								</div>
							</div>
						{:else}
							<div class="roles">
								{#each roles as role}
									<article class="role">
										<p class="ghost" aria-hidden="true">{role.ghost}</p>
										<div class="detail">
											<p class="when">{role.meta}</p>
											<h3>{role.title}</h3>
											<ul>
												{#each role.lines as line}
													<li>{line}</li>
												{/each}
											</ul>
										</div>
									</article>
								{/each}
							</div>
						{/if}
					{/key}
				</div>
			</article>
			{/if}
		</div>
	{/if}

	{#if enlarged}
		<div class="lightbox" role="dialog" aria-modal="true" aria-label={enlarged.alt}>
			<button
				type="button"
				class="lightbox-dismiss"
				aria-label="Close image"
				onclick={() => (enlarged = null)}
			></button>
			<img src={enlarged.src} alt="" />
		</div>
	{/if}
</section>

<style>
	.cinema-home {
		--ink: #f3f3f1;
		--bg: #090909;
		--muted: #b9b9b4;
		--accent-lime: #b8f36b;
		--intro-scale: 7.5;
		position: relative;
		min-height: 100dvh;
		background: var(--bg);
		color: var(--ink);
		font-family: 'DM Sans', system-ui, sans-serif;
		overflow: hidden;
	}

	@media (min-width: 768px) {
		.cinema-home {
			--intro-scale: 11;
		}
	}

	@media (min-width: 1200px) {
		.cinema-home {
			--intro-scale: 14;
		}
	}

	:global(html:has(.cinema-home)) {
		background: #090909;
		color-scheme: dark;
	}

	:global(body:has(.cinema-home) .skip-link) {
		border: 0;
		border-radius: 0;
		background: #f3f3f1;
		box-shadow: none;
		color: #111;
		font-weight: 500;
		letter-spacing: 0;
		text-transform: none;
	}

	:global(body:has(.cinema-home)) {
		background: #090909;
		background-image: none;
		color: #f3f3f1;
	}

	:global(html:has(.cinema-home.is-open)),
	:global(body:has(.cinema-home.is-open)) {
		height: 100%;
		overflow: hidden;
	}

	/* z: grain 8, poster type 2/4, figure 3, meta 5, mark 20 */
	.grain {
		position: fixed;
		inset: 0;
		z-index: 8;
		pointer-events: none;
		opacity: 0.16;
		background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='180' height='180'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.85' numOctaves='2' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='180' height='180' filter='url(%23n)' opacity='.55'/%3E%3C/svg%3E");
		mix-blend-mode: overlay;
	}

	.mark {
		position: fixed;
		inset: 0;
		z-index: 20;
		display: grid;
		place-items: center;
		pointer-events: none;
	}

	.mark a {
		pointer-events: auto;
		color: var(--ink);
		font-family: 'Bebas Neue', 'Arial Narrow', sans-serif;
		font-size: 1.9rem;
		font-weight: 400;
		line-height: 0.8;
		letter-spacing: 0.16em;
		text-decoration: none;
		text-indent: 0.16em;
		transform: translateY(0) scale(var(--intro-scale));
		transform-origin: center center;
		animation: settle 0.9s cubic-bezier(0.22, 0.85, 0.28, 1) 2s forwards;
	}

	.mark a .word {
		display: inline-block;
	}

	.mark a .word > span {
		display: inline-block;
		animation: letter 0.7s cubic-bezier(0.16, 1, 0.3, 1) both;
	}

	.mark a .word > span:nth-child(2) {
		animation-delay: 0.08s;
	}

	.mark a .word > span:nth-child(3) {
		animation-delay: 0.16s;
	}

	.mark a.title {
		letter-spacing: 0.08em;
		text-indent: 0.08em;
	}

	.word.morph {
		animation: morph 0.5s cubic-bezier(0.16, 1, 0.3, 1) both;
	}

	.mark a:focus-visible {
		outline: 2px solid var(--ink);
		outline-offset: 6px;
	}

	.stage {
		position: relative;
		z-index: 1;
		display: grid;
		height: 100dvh;
		min-height: 100dvh;
		grid-template-columns: minmax(16rem, 22rem) minmax(0, 1fr) minmax(18rem, 26rem);
		align-items: center;
		padding: 4.25rem 1.75rem 1.5rem;
		visibility: hidden;
		opacity: 0;
		animation: reveal 0.8s cubic-bezier(0.16, 1, 0.3, 1) 2.28s forwards;
	}

	.poster {
		position: relative;
		z-index: 1;
		display: flex;
		grid-column: 1 / -1;
		grid-row: 1;
		height: 100%;
		min-height: 0;
		align-items: flex-end;
		justify-content: center;
	}

	.poster h1 {
		position: absolute;
		inset: 0;
		margin: 0;
		font-weight: 400;
	}

	.line {
		position: absolute;
		left: 50%;
		z-index: 2;
		width: max-content;
		max-width: 100vw;
		transform: translateX(-50%);
		font-family: 'Bebas Neue', 'Arial Narrow', sans-serif;
		font-size: clamp(2.35rem, 9.4vw, 10.25rem);
		line-height: 0.82;
		letter-spacing: 0.01em;
		text-transform: uppercase;
		white-space: nowrap;
		pointer-events: none;
	}

	@media (max-width: 380px) {
		.line { font-size: clamp(3.8rem, 20vw, 4.8rem); }
		.contact-email { font-size: 0.9rem; gap: 0.6rem; }
	}

	.back {
		top: 8%;
		z-index: 2;
		color: var(--ink);
	}

	.front {
		bottom: 12%;
		z-index: 4;
		color: #fff;
		mix-blend-mode: difference;
	}

	.figure {
		position: relative;
		z-index: 3;
		display: flex;
		height: 100%;
		min-height: 0;
		align-items: flex-end;
		justify-content: center;
	}

	.figure img {
		display: block;
		height: 100%;
		width: auto;
		max-width: min(78vw, 520px);
		object-fit: contain;
		object-position: center bottom;
		filter: grayscale(1) contrast(1.08);
		user-select: none;
	}

	.echo {
		position: absolute;
		bottom: 0;
		left: 50%;
		z-index: 1;
		height: 100%;
		opacity: 0.42;
		transform: translateX(calc(-50% - 12px));
	}

	.subject {
		position: relative;
		z-index: 2;
	}

	.about,
	.rail {
		position: relative;
		z-index: 5;
	}

	.about {
		grid-column: 1 / 3;
		grid-row: 1;
		align-self: center;
		justify-self: start;
		width: min(36rem, calc(50vw - 13rem));
		max-width: none;
		margin-right: 2rem;
	}

	.about p {
		margin: 0;
		color: var(--muted);
		font-size: 1.2rem;
		line-height: 1.4;
	}

	.about strong {
		display: block;
		margin-bottom: 0.7rem;
		color: var(--ink);
		font-size: 1.45rem;
		font-weight: 500;
		line-height: 1.2;
	}

	.socials {
		display: flex;
		gap: 0.65rem;
		margin: 1.15rem 0 0;
		padding: 0;
		list-style: none;
	}

	.socials a {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		width: 2.75rem;
		height: 2.75rem;
		color: var(--ink);
	}

	.socials a:hover {
		color: #8a8a86;
	}

	.socials a:focus-visible {
		outline: 2px solid var(--ink);
		outline-offset: 3px;
	}

	.sr {
		position: absolute;
		width: 1px;
		height: 1px;
		padding: 0;
		margin: -1px;
		overflow: hidden;
		clip: rect(0, 0, 0, 0);
		white-space: nowrap;
		border: 0;
	}

	.rail {
		display: flex;
		pointer-events: auto;
		grid-column: 3;
		grid-row: 1;
		align-self: center;
		justify-self: end;
		flex-direction: column;
		align-items: flex-start;
		gap: 2.15rem;
		margin-left: 1rem;
		text-align: left;
		visibility: hidden;
		opacity: 0;
		animation: reveal 0.8s cubic-bezier(0.16, 1, 0.3, 1) 2.28s forwards;
	}

	.rail a {
		display: inline-flex;
		align-items: center;
		gap: 0.28em;
		color: #8a8a86;
		font-family: 'Bebas Neue', 'Arial Narrow', sans-serif;
		font-size: clamp(2.55rem, 4.15vw, 4.5rem);
		line-height: 0.86;
		letter-spacing: 0.03em;
		white-space: nowrap;
		text-decoration: none;
		text-transform: uppercase;
		transition: color 0.2s ease;
	}

	.rail a::before {
		content: '';
		width: 0.34em;
		height: 0.34em;
		flex: none;
		background: currentColor;
		clip-path: polygon(0 0, 100% 50%, 0 100%);
		opacity: 0;
	}

	.rail a[aria-current='page'] {
		color: var(--ink);
	}

	.rail a[aria-current='page']::before {
		opacity: 1;
		color: var(--accent-lime);
	}

	.rail:hover a {
		color: #8a8a86;
	}

	.rail:hover a::before {
		opacity: 0;
	}

	.rail:hover a:hover,
	.rail a:focus-visible {
		color: var(--ink);
	}

	.rail:has(a:focus-visible) a[aria-current='page']:not(:focus-visible) {
		color: #8a8a86;
	}

	.rail:hover a:hover::before,
	.rail a:focus-visible::before {
		opacity: 1;
	}

	.rail a:active {
		transform: scale(0.98);
	}

	.rail a:focus-visible {
		outline: 2px solid var(--ink);
		outline-offset: 4px;
	}

	.mark a .word {
		display: inline-block;
		white-space: nowrap;
	}

	.mark a.title {
		letter-spacing: 0.08em;
		text-indent: 0.08em;
	}

	.settled .mark a .word.morph {
		animation: morph 0.5s cubic-bezier(0.16, 1, 0.3, 1) both;
	}

	.veil {
		position: fixed;
		inset: 0;
		z-index: 12;
		background: #090909;
		transform-origin: 50% 1.7rem;
		animation: expand 0.72s cubic-bezier(0.7, 0, 0.2, 1) forwards;
	}

	.veil.shut {
		animation: collapse 0.52s cubic-bezier(0.7, 0, 0.2, 1) forwards;
	}

	.about-page {
		display: grid;
		height: 100%;
		grid-template-columns: minmax(17rem, 20rem) minmax(0, 1fr);
		grid-template-rows: minmax(0, 1fr);
		align-items: center;
		gap: 2.75rem;
		overflow: hidden;
		padding: 6.25rem 20.25rem 3rem 3.5rem;
		opacity: 0;
		transform: translateY(14px);
		animation: rise 0.7s cubic-bezier(0.16, 1, 0.3, 1) 0.4s forwards;
	}

	.about-page:not(.work-page):not(.skills-page):not(.contact-page) .swap > .ghost {
		display: none;
	}

	.veil.shut .about-page {
		animation: none;
		opacity: 0;
	}

	.work-page {
		display: block;
		height: 100%;
		overflow: hidden;
	}

	.work-stage {
		position: relative;
		height: 100%;
		min-height: 0;
	}

	.reel {
		height: 100%;
		overflow: hidden;
		cursor: grab;
		touch-action: none;
		mask-image: linear-gradient(90deg, transparent, #000 2.5rem, #000 calc(100% - 3rem), transparent);
	}

	.reel:active {
		cursor: grabbing;
	}

	.reel-track {
		display: flex;
		align-items: stretch;
		gap: 3rem;
		height: 100%;
		width: max-content;
		padding-inline: 0.4rem;
		will-change: transform;
	}

	.mobile-reel-end {
		display: none;
	}

	.card {
		position: relative;
		display: flex;
		flex: 0 0 34rem;
		flex-direction: column;
		gap: 1.1rem;
		height: 100%;
		margin: 0;
		padding: 0.2rem 0 0.4rem;
		border: 0;
		background: transparent;
		color: inherit;
		text-align: left;
		cursor: pointer;
	}

	.card-open {
		position: absolute;
		inset: 0;
		z-index: 1;
		margin: 0;
		padding: 0;
		border: 0;
		background: transparent;
		cursor: pointer;
	}

	.card:has(.card-open:hover) .card-name,
	.card:has(.card-open:focus-visible) .card-name {
		color: var(--accent-lime);
	}

	.card-link {
		position: relative;
		z-index: 2;
		display: block;
		width: max-content;
		max-width: 100%;
		overflow: hidden;
		color: var(--ink);
		font-size: 0.92rem;
		letter-spacing: 0.01em;
		text-overflow: ellipsis;
		white-space: nowrap;
		text-decoration: none;
		border-bottom: 1px solid #3a3a38;
	}

	.card-link:hover,
	.card-link:focus-visible {
		border-bottom-color: var(--accent-lime);
	}

	.card-head {
		display: grid;
		grid-template-columns: minmax(0, 1fr) auto;
		align-items: center;
		column-gap: 1.25rem;
		min-height: 13.4rem;
	}

	.card-index {
		color: var(--accent-lime);
		font-family: 'Bebas Neue', 'Arial Narrow', sans-serif;
		font-size: 7.5rem;
		line-height: 0.8;
		letter-spacing: 0.02em;
		opacity: 0.28;
		pointer-events: none;
		user-select: none;
	}

	.card-copy {
		display: flex;
		flex-direction: column;
		gap: 0.4rem;
		min-width: 0;
	}

	.card-kicker {
		color: #8a8a86;
		font-size: 0.82rem;
		letter-spacing: 0.04em;
	}

	.card-name {
		color: var(--ink);
		font-family: 'Bebas Neue', 'Arial Narrow', sans-serif;
		font-size: 4.6rem;
		font-weight: 400;
		letter-spacing: 0.02em;
		line-height: 0.84;
		text-transform: uppercase;
		white-space: nowrap;
	}

	.card-line {
		display: -webkit-box;
		min-height: 2.8rem;
		overflow: hidden;
		color: var(--muted);
		font-size: 0.98rem;
		line-height: 1.4;
		-webkit-box-orient: vertical;
		-webkit-line-clamp: 2;
	}

	.card-shot {
		position: relative;
		display: flex;
		flex: 1 1 auto;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		gap: 0.7rem;
		min-height: 0;
		overflow: visible;
		border: 0;
		background: transparent;
	}

	.card-shot img {
		width: 100%;
		height: 46%;
		object-fit: cover;
		object-position: top center;
		border: 5px solid #d4d4d0;
		border-radius: 0.9rem;
		filter: none;
		box-shadow: 0 18px 40px rgba(0, 0, 0, 0.5);
		transition: transform 0.7s cubic-bezier(0.16, 1, 0.3, 1);
	}

	.card-shot img:first-child:not(:only-child) {
		transform: rotate(-1.6deg);
	}

	.card-shot img:last-child:not(:only-child) {
		transform: rotate(1.4deg);
	}

	.card-shot img:only-child {
		width: 100%;
		height: 100%;
		max-height: none;
		object-fit: cover;
		object-position: top center;
	}

	.card.is-phones .card-shot {
		flex-direction: row;
		align-items: flex-end;
		justify-content: center;
		gap: 0.85rem;
	}

	.card.is-phones .card-shot img {
		width: auto;
		height: 100%;
		max-width: 46%;
		max-height: none;
		object-fit: contain;
	}

	.card:hover .card-shot img:first-child:not(:only-child),
	.card:focus-within .card-shot img:first-child:not(:only-child) {
		transform: rotate(-3deg) translateY(-0.35rem);
	}

	.card:hover .card-shot img:last-child:not(:only-child),
	.card:focus-within .card-shot img:last-child:not(:only-child) {
		transform: rotate(2.4deg) translateY(-0.7rem);
	}

	.card:hover .card-shot img:only-child,
	.card:focus-within .card-shot img:only-child {
		transform: scale(1.03);
	}

	.card:focus-within {
		outline: 2px solid var(--ink);
		outline-offset: 4px;
	}

	.work-page.is-reading .reel {
		opacity: 0;
		filter: blur(12px);
		transform: scale(1.08);
		pointer-events: none;
	}

	.reel {
		transition:
			opacity 0.55s ease,
			filter 0.55s ease,
			transform 0.75s cubic-bezier(0.16, 1, 0.3, 1);
	}

	.dossier {
		position: absolute;
		inset: 0;
		z-index: 2;
		display: flex;
		flex-direction: column;
		min-height: 0;
		animation: zoom-in 0.72s cubic-bezier(0.16, 1, 0.3, 1);
	}

	.reel-back {
		display: inline-flex;
		align-self: flex-start;
		align-items: center;
		gap: 0.55rem;
		margin: 0 0 1rem;
		padding: 0.55rem 0.95rem 0.45rem;
		border: 1px solid #f3f3f1;
		background: #f3f3f1;
		color: #090909;
		font-family: 'Bebas Neue', 'Arial Narrow', sans-serif;
		font-size: 1.35rem;
		letter-spacing: 0.08em;
		line-height: 1;
		text-transform: uppercase;
		cursor: pointer;
	}

	.reel-back:hover,
	.reel-back:focus-visible {
		background: #ffffff;
		color: #090909;
	}

	.reel-back:focus-visible {
		outline: 2px solid var(--ink);
		outline-offset: 4px;
	}

	.dossier .frame {
		flex: 1 1 auto;
		width: min(100%, 82rem);
		height: auto;
		min-height: 0;
		max-width: 82rem;
	}

	@keyframes zoom-in {
		from {
			opacity: 0;
			transform: scale(0.86);
			filter: blur(10px);
		}
		to {
			opacity: 1;
			transform: none;
			filter: none;
		}
	}

	.work-page .frame {
		width: min(100%, 99rem);
		max-width: 99rem;
		justify-self: start;
	}

	.work-page .piece,
	.work-page .detail,
	.work-page .stills {
		width: 100%;
		max-width: 100%;
	}

	.work-page .piece-copy p,
	.work-page .case,
	.work-page .case p {
		width: 100%;
		max-width: 100%;
		overflow-wrap: break-word;
	}

	.story {
		align-self: stretch;
		max-height: 100%;
		overflow: hidden;
	}

	.index {
		display: flex;
		flex-direction: column;
		align-items: flex-start;
		gap: 0.3rem;
		margin-top: 0;
	}

	.index p:first-child {
		margin-top: 0;
	}

	.index p {
		margin: 0.85rem 0 0.15rem;
		color: #6f6f6c;
		font-size: 1.05rem;
	}

	.index button {
		display: inline-flex;
		align-items: center;
		gap: 0.35em;
		padding: 0;
		border: 0;
		background: transparent;
		color: #8a8a86;
		font-family: 'Bebas Neue', 'Arial Narrow', sans-serif;
		font-size: clamp(2rem, 2.5vw, 2.6rem);
		line-height: 0.95;
		letter-spacing: 0.03em;
		text-align: left;
		text-transform: uppercase;
		white-space: nowrap;
		cursor: pointer;
	}

	.index button::before {
		content: '';
		width: 0.34em;
		height: 0.34em;
		flex: none;
		background: currentColor;
		clip-path: polygon(0 0, 100% 50%, 0 100%);
		opacity: 0;
	}

	.index button[aria-pressed='true'] {
		color: var(--ink);
	}

	.index button[aria-pressed='true']::before {
		opacity: 1;
		color: var(--accent-lime);
	}

	.index:hover button {
		color: #8a8a86;
	}

	.index:hover button:hover,
	.index button:focus-visible {
		color: var(--ink);
	}

	.index:hover button::before {
		opacity: 0;
	}

	.index:hover button:hover::before,
	.index button:focus-visible::before,
	.index button[aria-pressed='true']::before {
		opacity: 1;
	}

	.index:hover button[aria-pressed='true']:not(:hover)::before {
		opacity: 0;
	}

	.index button:focus-visible {
		outline: 2px solid var(--ink);
		outline-offset: 4px;
	}

	.index button:active {
		transform: scale(0.98);
	}

	.frame {
		position: relative;
		align-self: stretch;
		height: 100%;
		min-width: 0;
		min-height: 0;
		overflow: hidden;
		padding: 0.25rem 0 0;
	}

	.roles {
		display: flex;
		flex-direction: column;
		gap: 3.25rem;
		height: 100%;
		padding-bottom: 2rem;
		overflow: auto;
		scrollbar-width: thin;
		scrollbar-color: #3a3a38 transparent;
	}

	.role {
		position: relative;
	}

	.role .detail {
		padding-top: 5.4rem;
	}

	.piece {
		height: 100%;
	}

	.piece.has-still {
		height: 100%;
		min-height: 0;
		overflow-x: hidden;
		overflow-y: auto;
		scrollbar-width: none;
	}

	.piece.has-still::-webkit-scrollbar {
		display: none;
	}

	.piece.has-still .stills,
	.piece.has-still > .shot {
		flex: none;
		height: 26rem;
	}

	.case {
		display: flex;
		flex-direction: column;
		gap: 1.45rem;
		width: 100%;
		max-width: none;
		margin-top: 1.75rem;
		padding-bottom: 2.5rem;
	}

	.case h4 {
		margin: 0 0 0.4rem;
		color: var(--ink);
		font-family: 'Bebas Neue', 'Arial Narrow', sans-serif;
		font-size: 1.55rem;
		font-weight: 400;
		letter-spacing: 0.04em;
		line-height: 1;
	}

	.case p {
		margin: 0;
		color: var(--muted);
		font-size: 1.02rem;
		line-height: 1.5;
	}

	.case p + p {
		margin-top: 0.75rem;
	}

	.piece .detail {
		padding-top: 5.6rem;
	}

	.piece-copy p {
		margin: 0;
		color: var(--muted);
		font-size: 1.08rem;
		line-height: 1.45;
	}

	.visit {
		width: fit-content;
		margin-top: 0.35rem;
		color: var(--ink);
		font-size: 0.92rem;
		letter-spacing: 0.02em;
		text-decoration: none;
		border-bottom: 1px solid color-mix(in srgb, var(--accent-lime) 48%, #3a3a38);
	}

	.visit:hover {
		border-bottom-color: var(--accent-lime);
	}

	.visit:focus-visible {
		outline: 2px solid var(--ink);
		outline-offset: 3px;
	}

	.stills {
		display: flex;
		flex: none;
		align-items: flex-start;
		gap: 0.55rem;
		height: 26rem;
		min-height: 0;
		margin-top: 1rem;
		overflow-x: auto;
		overflow-y: hidden;
		scroll-snap-type: x mandatory;
		scrollbar-width: none;
	}

	.stills::-webkit-scrollbar {
		display: none;
	}

	.shot {
		display: block;
		margin: 0;
		padding: 0;
		border: 0;
		background: transparent;
		cursor: zoom-in;
	}

	.shot:focus-visible {
		outline: 2px solid var(--ink);
		outline-offset: 3px;
	}

	.stills .shot {
		flex: 0 0 auto;
		height: 100%;
		scroll-snap-align: start;
	}

	.stills .still {
		box-sizing: border-box;
		width: auto;
		height: 100%;
		max-width: none;
		max-height: 100%;
		margin: 0;
		object-fit: contain;
		object-position: center;
		border: 1px solid #b9b9b4;
		border-radius: 0.7rem;
		filter: none;
	}

	.piece.has-still > .shot .still {
		height: 100%;
		margin-top: 0;
	}

	.lightbox {
		position: fixed;
		inset: 0;
		z-index: 40;
		display: grid;
		place-items: center;
		padding: 4vh 4vw;
	}

	.lightbox-dismiss {
		position: absolute;
		inset: 0;
		margin: 0;
		padding: 0;
		border: 0;
		background: rgba(9, 9, 9, 0.9);
		cursor: zoom-out;
	}

	.lightbox img {
		position: relative;
		z-index: 1;
		width: auto;
		height: auto;
		max-width: min(72rem, 92vw);
		max-height: 88vh;
		object-fit: contain;
		border: 1px solid #b9b9b4;
		border-radius: 0.7rem;
		pointer-events: none;
	}

	.still {
		display: block;
		box-sizing: border-box;
		width: min(100%, 52rem);
		height: auto;
		max-height: 100%;
		margin-top: 1.35rem;
		object-fit: contain;
		object-position: left center;
		border: 1px solid #b9b9b4;
		border-radius: 0.7rem;
		filter: grayscale(1) contrast(1.05);
	}

	.swap {
		position: relative;
		height: 100%;
		animation: swap 0.55s cubic-bezier(0.16, 1, 0.3, 1) both;
	}

	.ghost {
		position: absolute;
		top: 0;
		left: 0;
		max-width: 100%;
		margin: 0;
		overflow: hidden;
		color: #f3f3f1;
		font-family: 'Bebas Neue', 'Arial Narrow', sans-serif;
		font-size: clamp(3.6rem, 6vw, 6rem);
		line-height: 0.8;
		letter-spacing: 0.02em;
		text-transform: uppercase;
		white-space: nowrap;
		opacity: 0.14;
		pointer-events: none;
		user-select: none;
	}

	.detail {
		position: relative;
		z-index: 1;
		display: flex;
		flex-direction: column;
		gap: 1.2rem;
		width: 100%;
		max-width: none;
		padding-top: 6.75rem;
	}

	.detail.is-bio {
		display: grid;
		grid-template-columns: minmax(0, 1fr) auto;
		align-items: start;
		gap: 1.25rem 1.75rem;
		height: 100%;
		padding-top: 5.2rem;
		overflow-y: auto;
		scrollbar-width: thin;
		scrollbar-color: #3a3a38 transparent;
	}

	.bio {
		display: flex;
		flex-direction: column;
		align-self: start;
		gap: 1rem;
		width: 100%;
		max-width: none;
		min-height: 0;
	}

	.bio p {
		margin: 0;
		max-width: none;
		color: var(--muted);
		font-size: 1.35rem;
		line-height: 1.24;
	}

	.bio-portrait {
		display: block;
		position: sticky;
		top: 0;
		align-self: start;
		justify-self: end;
		width: auto;
		height: min(40rem, 70vh);
		max-width: 20rem;
		object-fit: contain;
		object-position: bottom;
		filter: grayscale(1) contrast(1.05);
	}

	.study {
		display: flex;
		flex-direction: column;
		gap: 1.15rem;
		margin-top: 0.85rem;
	}

	.credential {
		position: relative;
		display: flex;
		flex-direction: column;
		gap: 0.2rem;
		padding-left: 1.15rem;
	}

	.credential::before {
		content: '';
		position: absolute;
		left: 0;
		top: 0.48rem;
		width: 0.34rem;
		height: 0.34rem;
		border-radius: 50%;
		background: var(--accent-lime);
	}

	.credential + .credential {
		margin-top: 0.85rem;
	}

	.bio .study p.study-title {
		margin: 0;
		color: var(--ink);
		font-family: 'Bebas Neue', 'Arial Narrow', sans-serif;
		font-size: 2rem;
		font-weight: 400;
		letter-spacing: 0.04em;
		line-height: 1;
		text-transform: uppercase;
	}

	.bio .study p.study-degree {
		margin: 0;
		color: var(--ink);
		font-size: 1.15rem;
		font-weight: 500;
		line-height: 1.3;
	}

	.bio .study p.when {
		margin: 0;
		color: #8a8a86;
		font-size: 0.92rem;
		line-height: 1.3;
	}

	.bio .study p.study-note {
		margin: 0.35rem 0 0;
		color: var(--muted);
		font-size: 0.9rem;
		line-height: 1.4;
	}

	.detail h3 {
		margin: 0;
		color: var(--ink);
		font-size: clamp(1.45rem, 2vw, 1.9rem);
		font-weight: 500;
		line-height: 1.2;
	}

	.when {
		margin: 0;
		color: color-mix(in srgb, var(--accent-lime) 72%, #8a8a86);
		font-size: 0.92rem;
	}

	.detail ul {
		display: flex;
		flex-direction: column;
		gap: 1.15rem;
		margin: 0.2rem 0 0;
		padding: 0;
		list-style: none;
	}

	.detail li {
		margin: 0;
		color: var(--muted);
		font-size: 0.98rem;
		line-height: 1.55;
	}

	.contact-page {
		grid-template-columns: minmax(0, 1.05fr) minmax(20rem, 0.8fr);
		gap: clamp(2rem, 6vw, 6rem);
		padding-right: 20.25rem;
	}
	.contact-copy { max-width: 39rem; animation: contact-enter 650ms cubic-bezier(0.16, 1, 0.3, 1) 520ms both; }
	.contact-eyebrow, .form-label { display: flex; align-items: center; gap: 0.65rem; margin: 0 0 1.4rem; color: #a5a5a0; font-size: 0.68rem; font-weight: 600; letter-spacing: 0.16em; }
	.contact-eyebrow span { width: 0.5rem; height: 0.5rem; border-radius: 50%; background: var(--accent-lime); box-shadow: 0 0 1rem color-mix(in srgb, var(--accent-lime) 55%, transparent); }
	.contact-copy h1 { margin: 0; font-family: 'Bebas Neue', 'Arial Narrow', sans-serif; font-size: clamp(4rem, 8vw, 7.4rem); font-weight: 400; line-height: 0.85; letter-spacing: 0.015em; text-transform: uppercase; }
	.contact-copy h1 span { color: var(--accent-lime); }
	.contact-intro { max-width: 31rem; margin: 1.4rem 0 1.7rem; color: #aaa; font-size: 1rem; line-height: 1.65; }
	.contact-email { display: inline-flex; gap: 1.2rem; align-items: center; padding-bottom: 0.5rem; border-bottom: 1px solid #555; color: var(--ink); font-size: clamp(0.95rem, 1.5vw, 1.25rem); text-decoration: none; }
	.contact-email span, .contact-socials span { color: var(--accent-lime); transition: transform 180ms ease; }
	.contact-email:hover span, .contact-socials a:hover span { transform: translate(3px, -3px); }
	.contact-socials { display: flex; flex-wrap: wrap; gap: 1.25rem; margin-top: 2rem; }
	.contact-socials a { display: inline-flex; gap: 0.4rem; color: #aaa; font-size: 0.84rem; text-decoration: none; }
	.contact-socials a:hover { color: white; }
	.contact-form { padding: clamp(1.2rem, 2.5vw, 2rem); border: 1px solid #353535; background: #101010; animation: contact-enter 650ms cubic-bezier(0.16, 1, 0.3, 1) 640ms both; }
	.contact-form .form-label { margin-bottom: 1.5rem; color: #777; }
	.contact-form label { display: grid; gap: 0.55rem; margin-top: 1.15rem; color: #aaa; font-size: 0.75rem; }
	.contact-form input, .contact-form textarea { width: 100%; border: 0; border-bottom: 1px solid #414141; border-radius: 0; background: transparent; padding: 0.65rem 0; color: white; font: inherit; font-size: 0.95rem; outline: none; resize: vertical; transition: border-color 180ms ease; }
	.contact-form input:focus, .contact-form textarea:focus { border-color: var(--accent-lime); }
	.contact-form input::placeholder, .contact-form textarea::placeholder { color: #666; }
	.contact-form button { display: flex; width: 100%; justify-content: space-between; align-items: center; margin-top: 1.5rem; padding: 0.95rem 1rem; border: 0; background: var(--accent-lime); color: #090909; font: inherit; font-size: 0.9rem; font-weight: 700; cursor: pointer; transition: background 180ms ease, transform 180ms ease; }
	.contact-form button:hover { background: #d0ff91; transform: translateY(-2px); }
	.contact-form button span { font-size: 1.25rem; }
	.form-note { margin: 0.85rem 0 0; color: #777; font-size: 0.7rem; }
	@keyframes contact-enter { from { opacity: 0; transform: translateY(14px); } to { opacity: 1; transform: translateY(0); } }

	@media (min-width: 901px) {
		.rail {
			position: fixed;
			z-index: 16;
			top: 50%;
			right: 1.75rem;
			margin: 0;
			transform: translateY(-50%);
		}
	}

	@media (min-width: 901px) and (max-width: 2000px) {
		.about-page {
			grid-template-columns: minmax(10rem, 13rem) minmax(0, 1fr);
			gap: clamp(1.25rem, 1.8vw, 2rem);
			padding: 5.5rem 15rem 2rem 2rem;
		}
		.contact-page {
			grid-template-columns: minmax(0, 0.9fr) minmax(24rem, 1.1fr);
			gap: clamp(1.5rem, 3vw, 3rem);
			overflow-x: hidden;
			overflow-y: auto;
			padding: 5.5rem 18rem 2rem 2rem;
		}
		.contact-copy { width: min(100%, 39rem); }
		.contact-copy h1 { font-size: clamp(3.5rem, 5vw, 6rem); }
		.contact-form {
			position: relative;
			left: clamp(-6rem, -5vw, -3rem);
			width: min(100%, 56rem);
			justify-self: center;
		}

		.index button { font-size: clamp(1.8rem, 2.3vw, 2.2rem); }
		.rail a { font-size: clamp(2.1rem, 3vw, 3.2rem); }
		.detail.is-bio {
			grid-template-columns: minmax(0, 1fr) minmax(10rem, 15rem);
			gap: 1rem;
			padding-top: 4.5rem;
		}
		.bio { align-self: start; min-width: 0; gap: 0.85rem; }
		.bio p { font-size: clamp(1.05rem, 1.25vw, 1.2rem); line-height: 1.35; }
		.bio-portrait { height: min(34rem, 68vh); max-width: 15rem; }
	}

	@media (min-width: 901px) and (max-width: 1100px) {
		.about-page {
			grid-template-columns: minmax(9rem, 11rem) minmax(0, 1fr);
			gap: 1rem;
			padding-right: 13rem;
			padding-left: 1.5rem;
		}
		.contact-page {
			grid-template-columns: minmax(0, 1fr);
			grid-template-rows: auto auto;
			align-content: start;
			justify-items: center;
			overflow-x: hidden;
			overflow-y: auto;
			padding: 5.5rem 1.5rem 3rem;
		}
		.contact-copy { width: min(100%, 36rem); }
		.contact-copy h1 { font-size: clamp(3.5rem, 8vw, 5rem); }
		.contact-form { left: 0; width: min(100%, 42rem, calc(100vw - 24rem)); }

		.detail.is-bio { grid-template-columns: minmax(0, 1fr); }
		.bio-portrait {
			position: relative;
			top: auto;
			justify-self: start;
			height: min(18rem, 40vh);
		}
	}

	.settled .mark a,
	.settled .mark a span,
	.settled .stage,
	.settled .rail {
		animation: none;
	}

	.settled .mark a {
		transform: translateY(calc(-50dvh + 2.15rem)) scale(1);
	}

	.settled .mark a span {
		opacity: 1;
		transform: none;
	}

	.settled .mark a .word.morph {
		animation: morph 0.5s cubic-bezier(0.16, 1, 0.3, 1) both;
	}

	.settled .stage,
	.settled .rail {
		visibility: visible;
		opacity: 1;
	}

	@keyframes letter {
		from {
			opacity: 0;
			transform: translateY(0.4em);
		}
		to {
			opacity: 1;
			transform: none;
		}
	}

	@keyframes morph {
		from {
			opacity: 0;
			transform: scale(0.86);
		}
		to {
			opacity: 1;
			transform: none;
		}
	}

	@keyframes expand {
		from {
			transform: scale(0.05);
		}
		to {
			transform: scale(1);
		}
	}

	@keyframes collapse {
		from {
			transform: scale(1);
		}
		to {
			transform: scale(0.05);
		}
	}

	@keyframes swap {
		from {
			opacity: 0;
			transform: scale(0.92);
		}
		to {
			opacity: 1;
			transform: none;
		}
	}

	@keyframes rise {
		to {
			opacity: 1;
			transform: none;
		}
	}

	@keyframes settle {
		from {
			transform: translateY(0) scale(var(--intro-scale));
		}
		to {
			transform: translateY(calc(-50dvh + 2.15rem)) scale(1);
		}
	}

	@keyframes reveal {
		0% {
			visibility: hidden;
			opacity: 0;
		}
		12% {
			visibility: visible;
		}
		100% {
			visibility: visible;
			opacity: 1;
		}
	}

	.skills-page {
		position: relative;
		display: block;
		height: 100%;
		overflow: hidden;
		padding: 4.75rem 20.25rem 0 0;
		scrollbar-width: none;
	}

	.skills-page::-webkit-scrollbar {
		display: none;
	}

	.skill-carousels {
		position: absolute;
		inset: 0;
		z-index: 0;
		display: flex;
		flex-direction: column;
		justify-content: space-evenly;
		gap: 1.15rem;
		overflow: hidden;
		padding: 1.5rem 0 2rem;
		pointer-events: none;
		filter: blur(1.5px);
		mask-image: linear-gradient(180deg, transparent, #000 5%, #000 94%, transparent);
	}

	.skills-shade {
		position: absolute;
		inset: 0;
		z-index: 1;
		pointer-events: none;
		background:
			linear-gradient(180deg, rgba(9, 9, 9, 0.94), rgba(9, 9, 9, 0.86) 8%, rgba(9, 9, 9, 0.86) 92%, rgba(9, 9, 9, 0.95));
	}

	.skills-board {
		position: relative;
		z-index: 2;
		height: 100%;
		min-height: 100%;
		overflow-x: hidden;
		overflow-y: auto;
		padding-bottom: 4rem;
		scrollbar-width: none;
	}

	.skills-board::-webkit-scrollbar {
		display: none;
	}

	.skills-window {
		margin: 0;
		padding-left: 1.5rem;
		color: transparent;
		-webkit-text-stroke: 1.5px rgba(243, 243, 241, 0.8);
		font-family: 'Bebas Neue', 'Arial Narrow', sans-serif;
		font-size: clamp(7.5rem, 13.5vw, 13rem);
		font-weight: 400;
		letter-spacing: 0.015em;
		line-height: 0.76;
		text-transform: uppercase;
		white-space: nowrap;
		pointer-events: none;
		user-select: none;
	}

	.skills-read {
		position: relative;
		margin-top: -1.75rem;
		padding: 3.6rem 2.75rem 3rem 1.5rem;
	}

	.skills-lead {
		position: relative;
		z-index: 1;
		max-width: 40rem;
		margin: 0 0 1.6rem;
		color: var(--muted);
		font-size: 1.2rem;
		line-height: 1.45;
		text-wrap: balance;
	}

	.skill-rows {
		display: flex;
		flex-direction: column;
		margin: 0;
		padding: 0;
		list-style: none;
	}

	.skill-row {
		display: grid;
		grid-template-columns: 4.2rem minmax(0, 1fr);
		gap: 0.4rem 1.4rem;
		padding: 1.35rem 0 1.45rem;
		border-top: 1px solid #2a2a28;
		transition: border-color 0.25s ease;
	}
	.skill-row:first-child { border-top-color: color-mix(in srgb, var(--accent-lime) 45%, #2a2a28); }

	.skill-row > div {
		min-width: 0;
	}

	.skill-no {
		padding-top: 0.35rem;
		color: var(--accent-lime);
		font-family: 'Bebas Neue', 'Arial Narrow', sans-serif;
		font-size: 2.6rem;
		line-height: 0.8;
		opacity: 0.32;
	}

	.skill-row h3 {
		margin: 0;
		color: var(--ink);
		font-family: 'Bebas Neue', 'Arial Narrow', sans-serif;
		font-size: clamp(3.1rem, 4.6vw, 4.8rem);
		font-weight: 400;
		letter-spacing: 0.03em;
		line-height: 0.86;
		text-transform: uppercase;
	}

	.skill-note {
		margin: 0.4rem 0 0;
		color: var(--muted);
		font-size: 0.95rem;
		line-height: 1.4;
	}

	.skill-tools {
		display: flex;
		flex-wrap: wrap;
		gap: 0.7rem 0;
		margin: 0.85rem 0 0;
		padding: 0;
		list-style: none;
	}

	.skill-tools li {
		display: inline-flex;
		align-items: center;
		gap: 0.4rem;
		color: var(--ink);
		font-size: 1.05rem;
	}

	.skill-tools li + li::before {
		content: '';
		width: 1px;
		height: 0.75rem;
		margin: 0 0.85rem 0 0.15rem;
		background: #3a3a38;
	}

	.skill-tools :global(svg),
	.skill-tools img {
		flex: none;
		width: 18px;
		height: 18px;
		color: var(--ink);
		object-fit: contain;
	}

	.skill-tools img.is-light {
		padding: 1px;
		border-radius: 4px;
		background: #f4f4f4;
	}

	.skill-tools img[src$='react-logo.png'] {
		width: 22px;
		height: 22px;
	}

	.skill-row:hover {
		border-top-color: color-mix(in srgb, var(--accent-lime) 62%, #3a3a38);
	}

	.skill-row:hover .skill-no {
		opacity: 1;
	}

	.skill-carousels .pill-lane {
		overflow: hidden;
	}

	.pill-track {
		display: flex;
		width: max-content;
		animation: pill-rtl var(--pill-duration, 46s) linear infinite;
	}

	.pill-lane.is-forward .pill-track {
		animation-name: pill-ltr;
	}

	.pill-run {
		display: flex;
		gap: 0.8rem;
		padding-right: 0.8rem;
	}

	.pill {
		display: inline-flex;
		flex: none;
		align-items: center;
		gap: 0.6rem;
		padding: 0.72rem 1.35rem 0.72rem 0.62rem;
		border: none;
		border-radius: 999px;
		background: var(--skill);
		color: var(--ink);
		font-size: 1.35rem;
		line-height: 1;
		white-space: nowrap;
	}

	.pill :global(svg),
	.pill img {
		flex: none;
		width: 32px;
		height: 32px;
		color: var(--ink);
		object-fit: contain;
	}

	.pill img.is-plate {
		padding: 2px;
		border-radius: 5px;
		background: #111111;
	}

	.pill img.is-chip {
		padding: 2px;
		border-radius: 5px;
		background: #f4f4f4;
	}

	@keyframes pill-rtl {
		from {
			transform: translateX(0);
		}
		to {
			transform: translateX(-50%);
		}
	}

	@keyframes pill-ltr {
		from {
			transform: translateX(-50%);
		}
		to {
			transform: translateX(0);
		}
	}

	@media (min-width: 901px) {
		.skill-carousels,
		.skills-shade {
			right: 20.25rem;
		}

		.skill-carousels {
			mask-image:
				linear-gradient(180deg, transparent, #000 5%, #000 94%, transparent),
				linear-gradient(90deg, #000 0%, #000 86%, transparent 100%);
			mask-composite: intersect;
		}
	}

	@media (max-width: 900px) {
		.cinema-home {
			--intro-scale: 4.8;
			overflow-x: clip;
		}
		.line { font-size: clamp(3.8rem, 20vw, 8rem); }

		.stage {
			height: auto;
			grid-template-columns: 1fr;
			align-items: start;
			padding: 3.6rem 0.9rem calc(4.5rem + env(safe-area-inset-bottom));
		}

		.poster {
			grid-column: 1;
			grid-row: auto;
			order: 1;
			height: clamp(18rem, 50dvh, 25rem);
			min-height: 0;
			transform: translateY(1.5rem);
		}

		.about {
			grid-column: 1;
			grid-row: auto;
			align-self: start;
			order: 2;
			width: 100%;
			max-width: 36rem;
			margin: 1rem 0 0;
		}
		.about p { font-size: 0.94rem; line-height: 1.4; }
		.about strong { margin-bottom: 0.45rem; font-size: 1.1rem; }
		.socials { gap: 0.55rem; margin-top: 0.75rem; }
		.socials a { width: 2.5rem; height: 2.5rem; }

		.rail {
			grid-column: 1;
			grid-row: auto;
			order: 3;
			align-items: flex-start;
			gap: 1.15rem;
			margin: 1.35rem 0 0;
			text-align: left;
		}

		.rail a {
			font-size: 2.75rem;
		}

		.back {
			top: 6%;
		}

		.front {
			bottom: 8%;
		}

		.figure img {
			max-width: 90vw;
			height: 100%;
		}

		.echo {
			transform: translateX(calc(-50% - 7px));
		}

		.about-page,
		.work-page {
			height: 100%;
			grid-template-columns: 1fr;
			grid-template-rows: auto minmax(0, 1fr);
			align-content: start;
			gap: 1.5rem;
			overflow-x: hidden;
			overflow-y: auto;
			padding: 5rem 1.15rem calc(6.5rem + env(safe-area-inset-bottom));
		}
		.about-page:not(.work-page):not(.skills-page):not(.contact-page) { display: grid; }
		.about-page:not(.work-page):not(.skills-page):not(.contact-page) {
			padding-bottom: calc(10rem + env(safe-area-inset-bottom));
			scroll-padding-bottom: 8rem;
		}
		.about-page:not(.work-page):not(.skills-page):not(.contact-page) .frame { height: auto; min-height: 0; overflow: visible; }
		.about-page:not(.work-page):not(.skills-page):not(.contact-page) .ghost { display: none; }
		.about-page:not(.work-page):not(.skills-page):not(.contact-page) .detail { gap: 0.9rem; padding-top: 2rem; }
		.about-page:not(.work-page):not(.skills-page):not(.contact-page) .detail.is-bio { display: flex; height: auto; overflow: visible; padding-top: 0.5rem; }
		.about-page:not(.work-page):not(.skills-page):not(.contact-page) .bio { gap: 0.85rem; }
		.about-page:not(.work-page):not(.skills-page):not(.contact-page) .bio p { font-size: 1rem; line-height: 1.5; }
		.about-page:not(.work-page):not(.skills-page):not(.contact-page) .bio-portrait { max-height: 16rem; justify-self: center; margin-inline: auto; }
		.about-page:not(.work-page):not(.skills-page):not(.contact-page) .study { gap: 0.9rem; }
		.about-page:not(.work-page):not(.skills-page):not(.contact-page) .roles { height: auto; gap: 2.25rem; overflow: visible; }
		.about-page:not(.work-page):not(.skills-page):not(.contact-page) .role .detail { padding-top: 3.5rem; }

		.contact-page {
			display: grid;
			grid-template-columns: minmax(0, 1fr);
			grid-template-rows: auto auto;
			align-content: start;
			align-items: start;
			gap: 2.5rem;
			height: 100%;
			min-height: 100%;
			overflow-y: auto;
			padding: 5.75rem 1.2rem calc(7rem + env(safe-area-inset-bottom));
		}
		.contact-copy h1 { font-size: clamp(4rem, 16vw, 6.7rem); }
		.contact-intro { font-size: 0.92rem; }
		.contact-socials { gap: 1rem; margin-top: 1.5rem; }
		.contact-form { padding: 1.2rem; }

		.work-page {
			display: block;
			height: 100%;
			overflow-x: hidden;
			overflow-y: auto;
		}

		.work-stage { height: auto; min-height: 0; }
		.reel { height: auto; overflow: visible; cursor: auto; touch-action: pan-y; mask-image: none; }
		.reel-track {
			display: flex;
			flex-direction: column;
			align-items: stretch;
			gap: 2.6rem;
			height: auto;
			width: 100%;
			padding: 0;
			transform: none !important;
			will-change: auto;
		}
		.mobile-reel-end {
			display: block;
			margin: 0;
			padding: 0.8rem 0 1.5rem;
			border-top: 1px solid #383838;
			color: #777;
			font-size: 0.72rem;
			letter-spacing: 0.12em;
		}
		.mobile-reel-end span { color: #aaa; }

		.work-page.is-reading .reel {
			display: none;
		}

		.card {
			flex: none;
			width: 100%;
			height: auto;
			min-height: 0;
			gap: 1rem;
			padding: 0 0 1.5rem;
			border-bottom: 1px solid #303030;
		}

		.card-head {
			min-height: 0;
			align-items: start;
			column-gap: 0.5rem;
		}
		.card-copy { gap: 0.55rem; }

		.card-name {
			font-size: clamp(2.2rem, 11vw, 2.8rem);
		}

		.card-index {
			font-size: clamp(3rem, 14vw, 4.2rem);
		}
		.card-shot { flex: none; height: 15rem; margin-top: 0.35rem; overflow: hidden; }
		.card.is-trim .card-shot { height: auto; gap: 1rem; overflow: visible; }
		.card.is-trim .card-shot img {
			width: 100%;
			height: auto;
			aspect-ratio: 16 / 9;
			object-fit: contain;
			transform: none;
		}

		.skill-row {
			grid-template-columns: 2.25rem minmax(0, 1fr);
			gap: 0.35rem 0.55rem;
			padding-block: 1.1rem;
		}

		.skill-row h3 {
			font-size: clamp(2rem, 9vw, 2.7rem);
		}
		.skill-note { font-size: 0.82rem; }
		.skill-tools { gap: 0.55rem 0; }
		.skill-tools li { gap: 0.3rem; font-size: 0.87rem; }
		.skill-tools li + li::before { margin-right: 0.5rem; }

		.skills-window {
			padding-left: 1.15rem;
			font-size: clamp(5.2rem, 24vw, 7.5rem);
		}

		.skills-read {
			margin-top: 0;
			padding: 1.25rem 0.85rem 1.5rem;
		}
		.skills-page {
			display: block;
			height: 100%;
			padding: 5rem 0 0;
			overflow: hidden;
		}
		.skills-board { height: 100%; min-height: 0; padding-bottom: calc(6.5rem + env(safe-area-inset-bottom)); }
		.skill-carousels { opacity: 0.24; filter: blur(2.5px); }
		.skills-shade { background: linear-gradient(180deg, #090909f2, #090909e8 10%, #090909e8 90%, #090909f5); }

		.dossier {
			position: relative;
			height: auto;
			animation: none;
		}
		.dossier { padding-bottom: 2rem; }

		.story {
			max-height: none;
			overflow: visible;
		}

		.frame,
		.roles,
		.piece,
		.piece.has-still,
		.piece.has-story {
			height: auto;
			overflow: visible;
		}

		.piece.has-story .case {
			overflow: visible;
		}

		.stills,
		.piece.has-still > .shot {
			flex: none;
			height: auto;
			gap: 0.55rem;
			overflow-y: hidden;
		}

		.stills .shot,
		.stills .still {
			flex: 0 0 auto;
			width: auto;
			height: 28rem;
			max-width: none;
			object-fit: contain;
			filter: none;
		}

		.detail.is-bio {
			grid-template-columns: 1fr;
			height: auto;
			padding-top: 3.5rem;
		}

		.bio {
			max-width: none;
			padding-top: 0;
		}

		.bio-portrait {
			position: static;
			height: auto;
			max-height: 16rem;
			justify-self: start;
		}

		.rail {
			position: fixed;
			z-index: 16;
			right: auto;
			bottom: calc(0.8rem + env(safe-area-inset-bottom));
			left: 50%;
			top: auto;
			flex-direction: row;
			justify-content: space-around;
			align-items: center;
			gap: clamp(0.05rem, 0.8vw, 0.2rem);
			width: max-content;
			max-width: calc(100vw - 1.5rem);
			margin: 0;
			padding: 0.45rem 0.4rem;
			border: 1px solid #383838;
			border-radius: 999px;
			background: linear-gradient(135deg, rgb(255 255 255 / 12%), rgb(255 255 255 / 3%) 52%, rgb(255 255 255 / 8%)), rgb(20 20 20 / 66%);
			box-shadow: inset 0 1px rgb(255 255 255 / 16%), 0 10px 35px #0009;
			backdrop-filter: blur(24px) saturate(145%);
			-webkit-backdrop-filter: blur(24px) saturate(145%);
			transition: background 220ms ease, border-color 220ms ease, box-shadow 220ms ease;
			transform: translateX(-50%);
			visibility: visible;
			opacity: 1;
			animation: nav-arrive 500ms cubic-bezier(0.2, 0.8, 0.2, 1) 2.2s both;
		}
		.rail.is-scrolled {
			border-color: rgb(255 255 255 / 24%);
			background: linear-gradient(135deg, rgb(255 255 255 / 15%), rgb(255 255 255 / 5%) 52%, rgb(255 255 255 / 10%)), rgb(15 15 15 / 82%);
			box-shadow: inset 0 1px rgb(255 255 255 / 2%), 0 12px 36px #000b;
		}
		.mark a.is-scrolled {
			padding: 0.55rem 0.9rem;
			border: 1px solid rgb(255 255 255 / 20%);
			border-radius: 999px;
			background: linear-gradient(135deg, rgb(255 255 255 / 14%), rgb(255 255 255 / 4%) 55%, rgb(255 255 255 / 9%)), rgb(16 16 16 / 82%);
			box-shadow: inset 0 1px rgb(255 255 255 / 14%), 0 8px 28px #0008;
			backdrop-filter: blur(24px) saturate(145%);
			-webkit-backdrop-filter: blur(24px) saturate(145%);
		}

		.rail a {
			min-height: 2.35rem;
			justify-content: center;
			gap: 0.1rem;
			padding: 0.4rem 0.2rem;
			font-family: 'DM Sans', system-ui, sans-serif;
			font-size: clamp(0.75rem, 3.3vw, 0.92rem);
			font-weight: 700;
			letter-spacing: 0;
			line-height: 1;
			text-transform: none;
		}
		.rail a::before { width: 0.28rem; height: 0.28rem; }
	}

	@media (max-width: 380px) {
		.cinema-home { --intro-scale: 4.5; }
	}

	@keyframes nav-arrive { from { opacity: 0; transform: translate(-50%, 0.8rem); } to { opacity: 1; transform: translate(-50%, 0); } }

	@media (prefers-reduced-motion: reduce) {
		.mark a,
		.mark a span,
		.stage,
		.rail,
		.veil,
		.about-page,
		.swap,
		.word.morph,
		.pill-track {
			animation: none;
		}

		.pill-run:last-child {
			display: none;
		}

		.pill-run {
			flex-wrap: wrap;
		}

		.veil {
			transform: none;
		}
		.contact-copy, .contact-form { animation: none; opacity: 1; transform: none; }

		.about-page,
		.swap,
		.dossier {
			opacity: 1;
			transform: none;
		}

		.mark a {
			transform: translateY(calc(-50dvh + 2.15rem)) scale(1);
		}

		.mark a span {
			opacity: 1;
			transform: none;
		}

		.stage,
		.rail {
			visibility: visible;
			opacity: 1;
		}
	}
</style>
