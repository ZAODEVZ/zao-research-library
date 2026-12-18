---
topic: wavewarz
type: research
status: research-complete
last-validated: 2026-11-12
related-docs: 2041, 2472, 2479, 2483
original-query: "Ai music need ur alpha" and "I need a house wavewarz mix asap" (Zaal, ZAO DEVZ #2357 and #2358, 12 Nov 2026, for the AI vs HumanZ WaveWarZ battle)
tier: STANDARD
---

# 2484 - A house set from the WaveWarZ battle list, and the AI vs HumanZ alpha from 1,706 battles

> **One line:** Every WaveWarZ battle song lives on Audius, and Audius knows each song's genre, mood and BPM, so the whole catalogue (1,706 battles, 1,059 unique songs) was pulled and sorted in one evening. The house set: a 100-song A-list in BPM order (house, techno, disco, trance, garage and electro at any tempo, plus 120 to 128 BPM tracks that are not rap, rock or metal), with the loose 232-song shortlist behind it. The alpha: the catalogue is 41 percent rap and the money, not the poll or DJ Wavy, decides most splits; the 35 songs that say Suno or Udio on their Audius page win 47 percent of their battles against 41 percent for everything else; R&B and Electronic beat Hip-Hop on win rate; the win-rate leaders with volume are GodclouD, AporkALYPSE Now, OxQuan and PKMN CTO, and LUI has the most battles by far. **IMan mixes the A-list on MixZ; the alpha goes to Zaal for the humans side.**

Built 12 Nov 2026 from the wavewarz.info public API (battles, factors, volume) and the Audius API (resolve each musicLink for title, artist, genre, mood, bpm, duration, description, tags). Scripts: `MixZ-Local/ww-house-set.mjs` and `ww-alpha.mjs`; outputs in `MixZ-Local/sets/`. An "AI tag" means the song's own Audius description or tags name suno, udio, ai generated, stable audio, ace-step or mureka; an untagged song is not proof of human, so the AI-vs-human split below is a floor, not the team board.

1706 battles, 1501 decided. 881 battle songs resolved on Audius; 35 carry an AI tag in their Audius description or tags (suno, udio, ai generated, stable audio, ace-step, mureka); the rest are untagged, which is not proof of human.

## How battles are decided

- Poll winner matched the final winner in 641 of 1501 decided battles (43 percent).
- DJ Wavy matched the final winner in 635 (42 percent).
- Both agreed 361 times; poll alone 280; Wavy alone 274. The money (the chart) decides the split.

## Tagged AI songs vs the rest

| | Songs | Battles | Wins | Win rate |
|---|--:|--:|--:|--:|
| AI-tagged | 35 | 116 | 54 | 47% |
| Untagged | 846 | 2313 | 958 | 41% |

## Who wins (artists with 8+ battles, by win rate)

| Artist | Songs | Battles | Wins | Win rate | Vol SOL | AI-tagged songs |
|---|--:|--:|--:|--:|--:|--:|
| NDA_WaveWarz | 3 | 9 | 6 | 67% | 0.30 | 0 |
| Dope Stilo Music Club | 3 | 25 | 15 | 60% | 1.39 | 0 |
| srchappell | 25 | 51 | 30 | 59% | 3.06 | 24 |
| GodclouD | 17 | 91 | 52 | 57% | 22.65 | 0 |
| AporkALYPSE Now | 35 | 67 | 38 | 57% | 4.19 | 0 |
| Kate Murphy | 7 | 11 | 6 | 55% | 1.01 | 0 |
| DeCentralized Sounds  | 11 | 13 | 7 | 54% | 0.59 | 0 |
| PKMN CTO | 22 | 47 | 25 | 53% | 2.50 | 0 |
| OxQuan | 22 | 71 | 37 | 52% | 5.57 | 0 |
| Money Miller | 5 | 12 | 6 | 50% | 1.07 | 0 |
| LUI | 53 | 252 | 123 | 49% | 24.95 | 0 |
| GeEk MyTh | 26 | 73 | 33 | 45% | 8.62 | 0 |
| frameworkfortune | 18 | 31 | 14 | 45% | 1.27 | 0 |
| SteveStrange | 26 | 66 | 29 | 44% | 6.17 | 0 |
| Hurric4n3Ike | 22 | 118 | 50 | 42% | 6.82 | 0 |

## Genres by win rate (songs resolved, 20+ battles)

| Genre | Battles | Wins | Win rate |
|---|--:|--:|--:|
| Trap | 28 | 15 | 54% |
| R&B | 207 | 102 | 49% |
| Electronic | 163 | 77 | 47% |
| Rock | 154 | 66 | 43% |
| Metal | 127 | 54 | 43% |
| Hip-Hop | 1231 | 501 | 41% |
| Experimental | 69 | 27 | 39% |
| Pop | 115 | 45 | 39% |
| Latin | 55 | 21 | 38% |
| Alternative | 85 | 30 | 35% |

## Most money behind a song

| Song | Artist | Genre | Battles | Wins | Vol SOL | AI tag |
|---|---|---|--:|--:|--:|---|
| Fuck yo feelingZ  | GodclouD | Electronic | 28 | 19 | 10.15 |  |
| WaveWarZ, the electric vibez | BetterCallZaal | Electronic | 49 | 18 | 6.11 | yes |
| Limit Breaker Ft Cannon Jones | Kata7yst | Hip-Hop/Rap | 19 | 9 | 6.11 |  |
| Like you- Dj glitter Jones Taji Kamikaze | Cannon Jones973 | Electronic | 7 | 3 | 4.45 |  |
| Dale Vuelta 360 | LUI | Latin | 18 | 10 | 4.45 |  |
| HEART OPEN | Stilo World | Pop | 28 | 13 | 3.95 |  |
| Taji Kamikaze |  |  | 4 | 0 | 3.54 |  |
| Ultra Ego Jones-Cannon Jones973 | Cannon Jones973 | Hip-Hop/Rap | 7 | 3 | 3.45 |  |
| Sun | GodclouD | Hip-Hop/Rap | 14 | 5 | 3.31 |  |
| Cannon Jones973- Alotta Hooks  | Cannon Jones973 | Hip-Hop/Rap | 8 | 4 | 3.02 |  |
| Don't Try It | BennyJ504 | Hip-Hop/Rap | 3 | 0 | 2.99 |  |
| KILLING FLOOR | GodclouD | Alternative | 8 | 5 | 2.96 |  |

## AI-tagged songs (what the tag says)

- WaveWarZ, the electric vibez (BetterCallZaal): 18/49 wins. "A suno song i made as the start of a WavewarZ anthem | AI,ZAAL,ZAO,WAVEWARZ,BETTERCALLZAAL,WEB3"
- Lighthouse (srchappell): 3/4 wins. "Song produced with Suno, lyrics and ai art by S.R.Chappell | rap,hiphop,lighthouse,chill"
- SAY IT WITH YOUR CHEST (srchappell): 3/3 wins. "Suno produced music with lyrics and art by S.R.Chappell | alternativerock"
- Tomorrow Starts Tonight (srchappell): 3/3 wins. "Suno produced music with original lyrics and ai art by S.R.Chappell | garagerock,alternativerock,indierock"
- DREAM TIL’ YOU DIE (srchappell): 3/5 wins. ""Dream Til You Die" Suno produced with original lyrics by S.R.Chappell | hiphop,traphouse,rap"
- Ride Ride (srchappell): 2/2 wins. "Suno produced song with original lyrics and ai art by S.R.Chappell | blues"
- Eat Away Dough (srchappell): 2/3 wins. "Song made especially for Wave Warz Produced with Suno and lyrics by S.R.Chappell | "
- B3 G0n3_ 3ntr0py (r3plic4nt): 2/2 wins. "Created with an IRL vocal stem and Suno's 'add instrumental' feature | metal,matchmetal"
- Black Sheep, Black Roses (srchappell): 2/2 wins. "Suno produced music with original lyrics by S.R.Chappell | indie,alternative,pop,rap"
- LIFE'S TOO HARD TODAY (srchappell): 1/1 wins. "Original music from my old band Rocky and Her Hard Times. Lyrics and singing by S.R.Chappell. Horns added with Suno production. Ai art with "
- Repeating the Woes of the World (r3plic4nt): 1/3 wins. "Repeating the Woes of the World is built around a simple idea. The more things change, the more they stay the same. Human nature remains des"
- Toxic Love (srchappell): 1/2 wins. "Ai image and Suno produced music created with DJX-IIB and lyrics by S.R.Chappell | lovesong"
- Algorithm (srchappell): 1/2 wins. "Suno produced music with original lyrics by S.R.Chappell | pop,punk,alternative,blues,funny,clever"
- Super Star (srchappell): 1/1 wins. "Suno produced music with original lyrics by S.R.Chappell | "
- Poet's Kiss (srchappell): 1/2 wins. "Suno produced music with lyrics and art by S.R.Chappell | experimental"
- Rude Girl  (srchappell): 1/1 wins. "Suno produced music with original lyrics by S.R.Chappell | ska,twotone,reggae,dancehall"
- Round and Around (srchappell): 1/3 wins. "Suno produced music with original lyrics by S.R.Chappell | indie,funk,blues,psychedelic"
- Crying Blue for Your Comfort (r3plic4nt): 1/2 wins. "Created with Suno V3.5 | Grindcore"
- HIGHER THAN EVER (srchappell): 1/1 wins. "Suno produced song made with DJX-IIB track and lyrics by S.R.Chappell | funk,rap,triphop,dance"
- I'm Feelin' Myself (srchappell): 1/4 wins. "Suno song created with DFX-IIB loop track and original lyrics by S.R.Chappell | rock,beatbox"
- Don't Forget to Live (srchappell): 1/1 wins. "Suno produced music with original lyrics by S.R.Chappell | experimental,triphop,lively,dance"
- I'm a Giant  (srchappell): 1/1 wins. "Suno produced music with original lyrics by S.R.Chappell | alternative,indie,triphop,rap,420,chillax,high,cannabis"
- 9 d4yz  (r3plic4nt): 1/1 wins. "(WaveWarz AI Music Tourny Promo) | spokenword,hype,promo,wavewarz"
- Razor blade Roses Psycho sarah Taji Kamikaze (Cannon Jones973): 1/2 wins. "Cannon Jones973 new written bars and ai generated music written by Cannon Jones973 and new character Psycho sarah created by Cannon Jones973"
- Ahead of Humanity (Unhinged Mix) (r3plic4nt): 1/3 wins. "Created using an original song uploaded and remixed inside Suno | industrial"
## The house A-list (mix order, by BPM)

100 songs: genre house/techno/disco/trance/garage/dance/electro at any tempo, or 120 to 128 BPM and not rap/rock/metal. Sorted by BPM for the mix. The wider 232-song shortlist is in house-wavewarz-2026-11-12.md.

| BPM | Mood | Song | Artist | Genre | Len | Wins/Battles | Vol SOL | AI tag | Link |
| --: | --- | --- | --- | --- | --: | --: | --: | --- | --- |
| 72 | Sophisticated | Taji Kamikaze feat Dj Glitter Jones | Cannon Jones973 | Electronic | 2:49 | 5/12 | 1.18 |  | https://audius.co/CannonJones973/taji-kamikaze-feat-dj-glitter-jones-1 |
| 82 | Easygoing | Like you- Dj glitter Jones Taji Kamikaze | Cannon Jones973 | Electronic | 3:33 | 3/7 | 4.45 |  | https://audius.co/CannonJones973/like-you-dj-glitter-jones-taji-kamikaze |
| 84 |  | NO COMPOSURE | BennyJ504 | Jersey Club / New Orleans Bounce / Baltimore Club Electronic / Dance | 4:50 | 1/3 | 0.11 |  | https://audius.co/BennyJ504WaveWarz/no-composure |
| 85 | Peaceful | IM SO HIGH | GeEk MyTh | Electronic | 4:16 | 0/2 | 0.03 |  | https://audius.co/geekmyth/im-so-high |
| 88 | Cool | Hypnotic  | GeEk MyTh | Trance | 3:39 | 3/7 | 1.21 |  | https://audius.co/geekmyth/hypnotic |
| 90 | Peaceful | After Glow | SLAVA | Electronic | 2:32 | 0/2 | 0.06 |  | https://audius.co/IAM_SLAVA/after-glow |
| 90 | Gritty | Razor blade Roses Psycho sarah Taji Kamikaze | Cannon Jones973 | Electronic | 4:38 | 1/2 | 0.04 | yes | https://audius.co/CannonJones973/razor-blade-roses-psycho-sarah-taji-kamikaze |
| 90 |  | 1 OF 1 EDITION OF A DEGEN | GeEk MyTh | Electronic | 2:42 | 3/7 | 0.55 |  | https://audius.co/geekmyth/1-of-1-edition-of-a-degen |
| 95 | Aggressive | FRAUD CLOUD | KLIPPY | Electronic | 2:01 | 1/2 | 0.03 |  | https://audius.co/KLIPPY/fraud-cloud |
| 95 | Aggressive | COSPLAY GOD | KLIPPY | Electronic | 3:08 | 0/1 | 0.03 |  | https://audius.co/KLIPPY/cosplay-god |
| 95 | Aggressive | UNLOADED | KLIPPY | Electronic | 2:47 | 1/1 | 0.08 |  | https://audius.co/KLIPPY/unloaded |
| 97 | Aggressive | 404 HEART NOT FOUND | KLIPPY | Electronic | 1:24 | 1/1 | 0.03 |  | https://audius.co/KLIPPY/404-heart-not-found |
| 98 | Serious | Reminiscing Meditating  | Gesd1 | Dancehall | 2:58 | 0/4 | 0.05 |  | https://audius.co/GESD1/reminiscing-meditating |
| 101 |  | Pulse in the Breeze | SteveStrange | Disco | 3:09 | 2/3 | 0.28 |  | https://audius.co/SteveStrange/pulse-in-the-breeze |
| 103 | Energizing | I Can't Feel No Better | r3plic4nt | Electronic | 1:16 | 0/1 | 0.03 | yes | https://audius.co/shawnsporter/i-cant-feel-no-better |
| 110 | Cool | Jugbadi [bounce] ft Jaystreetz | Gesd1 | Dancehall | 2:03 | 1/2 | 0.11 |  | https://audius.co/GESD1/jugbadi-bounce-ft-jaystreetz |
| 114 | Energizing | SEVER | r3plic4nt | Electronic | 3:47 | 0/5 | 0.92 |  | https://audius.co/shawnsporter/sever |
| 115 | Fiery | WHO CUT THE LIGHTS | BennyJ504 | House | 4:32 | 2/3 | 0.16 |  | https://audius.co/BennyJ504WaveWarz/who-cut-the-lights |
| 115 | Empowering | IMAN AFRIKAH - RUDE BOY | IMan Afrikah | Dancehall | 3:02 | 1/3 | 0.01 |  | https://audius.co/IManAfrikah/iman-afrikah-rude-boy |
| 118 |  | Miss You | BennyJ504 | R&b / Hip-hop / 2-step Garage | 7:15 | 1/2 | 0.06 |  | https://audius.co/BennyJ504WaveWarz/miss-you |
| 120 | Fiery | Static Crown Pt.A | BennyJ504 | Afrobeats | 4:48 | 1/1 | 0.10 |  | https://audius.co/BennyJ504WaveWarz/static-crown-pta |
| 120 | Easygoing | Easy To Love | GeEk MyTh | Funk | 3:20 | 2/3 | 0.07 |  | https://audius.co/geekmyth/easy-to-love |
| 120 | Romantic | TWICE Demo | LUI | R&B/Soul | 3:16 | 2/3 | 0.21 |  | https://audius.co/luiwrites/twice-demo |
| 120 | Fiery | 100z | OxQuan | World | 4:06 | 1/10 | 0.39 |  | https://audius.co/_0xQuan/100z |
| 120 | Romantic | No Logo x MGM x LUI | LUI | Latin | 3:11 | 0/4 | 0.12 |  | https://audius.co/luiwrites/no-logo-x-mgm-x-lui |
| 120 | Tender | Lady Justice | JetDigital321 | Experimental | 3:01 | 0/1 | 0.01 |  | https://audius.co/jetdigital321/lady-justice |
| 120 |  | So High | Stilo World | Pop | 3:17 | 2/7 | 0.14 |  | https://audius.co/dopestilo/so-high |
| 120 | Energizing | Pierce The Veil | GeEk MyTh | Electronic | 3:45 | 2/4 | 0.07 |  | https://audius.co/geekmyth/pierce-the-veil |
| 120 | Energizing | Tipped  | GeEk MyTh | Electronic | 3:33 | 1/2 | 0.12 |  | https://audius.co/geekmyth/tipped-1 |
| 120 |  | Perfect Imperfections - Cyberpunk remix 16bit | GeEk MyTh | Electronic | 3:17 | 0/1 | 0.02 |  | https://audius.co/geekmyth/perfect-imperfections-cyberpunk-remix-16bit |
| 120 | Gritty | Is This Real | GeEk MyTh | Electronic | 3:13 | 2/2 | 0.17 |  | https://audius.co/geekmyth/is-this-real |
| 120 | Upbeat | HIGHER THAN EVER | srchappell | R&B/Soul | 4:56 | 1/1 | 0.00 | yes | https://audius.co/srchappell/higher-than-ever |
| 120 | Melancholy | LUC1D DR3VM_D3M0 | 𝙓𝙏𝙞𝙣𝙘𝙏 | Alternative | 2:53 | 0/1 | 0.02 |  | https://audius.co/XTincT_official/luc1d-dr3vm_d3m0 |
| 120 | Upbeat | Static Crown Pt.B  | BennyJ504 | World | 4:48 | 1/1 | 0.01 |  | https://audius.co/BennyJ504/static-crown-ptb |
| 120 | Melancholy | SCVRZ | 𝙓𝙏𝙞𝙣𝙘𝙏 | Experimental | 2:42 | 0/1 | 0.01 |  | https://audius.co/XTincT_official/scvrz |
| 120 | Aggressive | Hallowed Bop | AporkALYPSE Now | Dubstep | 3:12 | 1/1 | 0.05 |  | https://audius.co/AporkALYPSE78/hallowed-bop-1 |
| 120 |  | Ramone - Moving On | Stupid Records | R&B/Soul | 3:10 | 1/2 | 0.26 |  | https://audius.co/StupidRecords/ramone-moving-on |
| 120 | Stirring | ProveWavez x Hurric4n3Ike x IGoByLC | Hurric4n3Ike | R&B/Soul | 2:08 | 1/3 | 0.08 |  | https://audius.co/Hurric4n3Ike/provewavez-x-hurric4n3ike-x-igobylc |
| 120.5 | Melancholy | 3.Emotional Waves | Kate Murphy | R&B/Soul | 3:55 | 1/1 | 0.64 |  | https://audius.co/KateMurphy90/3emotional-waves |
| 121 |  | Divine Threads of the Cosmos | SteveStrange | Alternative | 4:29 | 0/2 | 0.11 |  | https://audius.co/SteveStrange/divine-threads-of-the-cosmos |
| 121 | Peaceful | Stardust In The Garden | GeEk MyTh | R&B/Soul | 5:00 | 2/2 | 0.45 |  | https://audius.co/geekmyth/stardust-in-the-garden-basic-mastered |
| 121.7 |  | Celestial Rhythms | SteveStrange | Experimental | 3:32 | 0/2 | 0.04 |  | https://audius.co/SteveStrange/celestial-rhythms |
| 122 |  | GodclouD - “GOING ROGUE” | GodclouD | Experimental | 3:26 | 1/2 | 0.57 |  | https://audius.co/GodclouD/godcloud-“going-rogue” |
| 122 | Sentimental | OldWavez *NIGHT* Edition x Hurric4n3Ike | Hurric4n3Ike | R&B/Soul | 2:05 | 3/4 | 0.10 |  | https://audius.co/Hurric4n3Ike/oldwavez-night-edition-x-hurric4n3ike |
| 122 | Brooding | 9 d4yz  | r3plic4nt | Experimental | 1:27 | 1/1 | 0.02 | yes | https://audius.co/shawnsporter/9-d4yz |
| 122 |  | Lucky, I’m in Love  | DeCentralized Sounds  | R&B/Soul | 4:41 | 1/2 | 0.04 |  | https://audius.co/MetaVerseSlim/lucky-im-in-love |
| 123 | Romantic | DND | PKMN CTO | R&B/Soul | 3:38 | 0/1 | 0.05 |  | https://audius.co/PKMNCTO/dnd |
| 123 | Sensual | Clean Out My Heart (Audio) | Hakeem Prime | R&B/Soul | 2:48 | 1/1 | 0.05 |  | https://audius.co/hakeemprime/clean-out-my-heart-audio |
| 123 | Sentimental | wondering_demov2 | 𝙓𝙏𝙞𝙣𝙘𝙏 | Electronic | 2:08 | 1/2 | 1.49 |  | https://audius.co/XTincT_official/wondering_demov2 |
| 124 | Empowering | SING | srchappell | Pop | 4:48 | 0/2 | 0.05 | yes | https://audius.co/srchappell/sing |
| 124 | Gritty | Get The Money | GeEk MyTh | Electronic | 2:10 | 1/1 | 0.55 |  | https://audius.co/geekmyth/get-the-money |
| 124 | Empowering | Jeets & Chads | ozthecryptogoat | Funk | 3:27 | 1/2 | 0.06 |  | https://audius.co/ozthecryptogoat/jeets-chads-2 |
| 124 | Sentimental | Ahogando | 𝙓𝙏𝙞𝙣𝙘𝙏 | Latin | 2:29 | 1/2 | 0.06 |  | https://audius.co/XTincT_official/ahogando |
| 124 | Empowering | IMAN AFRIKAH - CAN'T LET YOU GO | IMan Afrikah | Alternative | 2:47 | 0/1 | 0.11 |  | https://audius.co/IManAfrikah/iman-afrikah-cant-let-you-go |
| 124 | Sentimental | Ahogando | 𝙓𝙏𝙞𝙣𝙘𝙏 | Latin | 2:29 | 1/2 | 0.39 |  | https://audius.co/XTincT_official/xtinct-ahogando_master |
| 125 | Energizing | WaveWarZ, the electric vibez | BetterCallZaal | Electronic | 2:59 | 18/49 | 6.11 | yes | https://audius.co/bettercallzaal/wavewarz-the-electric-vibez |
| 125 | Energizing | Don't Forget Who You Are-N3m3sis  | Nemesis vs Ladyryn | Experimental | 4:24 | 1/1 | 0.01 |  | https://audius.co/NemesisLadyRyn/dont-forget-who-you-are-n3m3sis |
| 125 |  | Ambition ( Intro ) | Stilo World | Pop | 0:56 | 0/4 | 0.01 |  | https://audius.co/dopestilo/ambition-intro |
| 125 | Empowering | Run It Up  | PKMN CTO | R&B/Soul | 2:10 | 1/1 | 0.00 |  | https://audius.co/PKMNCTO/run-it-up |
| 125 | Aggressive | GODCLOWN | KLIPPY | Electronic | 1:42 | 1/1 | 0.04 |  | https://audius.co/KLIPPY/godclown |
| 126 |  | N3M3SIS - JOHN 3v16 | WaveWarZ Africa | Afro Beat | 1:17 | 0/4 | 0.14 |  | https://audius.co/WaveWarzAfrica/n3m3sis-john-3v16 |
| 126 | Empowering | N3M3SIS - DIFFERENT FRQ | WaveWarZ Africa | Alternative | 4:50 | 1/2 | 0.02 |  | https://audius.co/WaveWarzAfrica/n3m3sis-different-frq-1 |
| 126 | Sensual | Delicious Desires | Stormbourne | Experimental | 3:39 | 3/4 | 0.63 |  | https://audius.co/Stormbourne/delicious-desires |
| 126 | Romantic | Modern Love | BennyJ504 | R&B/Soul | 3:57 | 0/1 | 0.05 |  | https://audius.co/BennyJ504WaveWarz/modern-love |
| 126 | Peaceful | Dile Viento (Original Mix) | Yoshiro Mare | Deep House | 3:42 | 2/3 | 0.11 |  | https://audius.co/YoshiroMare/dile-viento-original-mix |
| 127 |  | Need Me | Kata7yst | R&B/Soul | 4:18 | 1/4 | 0.15 |  | https://audius.co/Kata7yst/need-me |
| 127 | Melancholy | Granny Said Beware (Retrospect) | Retrospect | Experimental | 3:07 | 0/2 | 0.12 |  | https://audius.co/Retrospect/granny-said-beware-retrospect |
| 127 | Gritty | Dubbin You Down | AporkALYPSE Now | Electronic | 3:03 | 0/1 | 0.03 |  | https://audius.co/AporkALYPSE78/dubbin-you-down |
| 127 |  | Need Me | Kata7yst | R&B/Soul | 4:18 | 1/1 | 0.09 |  | https://audius.co/Kata7yst/need-merev |
| 128 | Peaceful | Blowing Kisses in the Wind | srchappell | Pop | 3:47 | 1/2 | 0.01 |  | https://audius.co/srchappell/blowing-kisses-in-the-wind |
| 128 | Upbeat | Sunflowers Over Skulls | srchappell | Alternative | 3:15 | 0/1 | 0.05 | yes | https://audius.co/srchappell/sunflowers-over-skulls |
| 128 | Empowering | IMan Afrikah - LIKKU MISS | WaveWarZ Africa | Alternative | 3:26 | 1/1 | 0.01 |  | https://audius.co/WaveWarzAfrica/iman-afrikah-likku-miss |
| 128 | Empowering | 4 Relms By Shikulu Bantu | WaveWarZ Africa | Soundtrack | 4:04 | 1/1 | 0.01 |  | https://audius.co/WaveWarzAfrica/4-relms-by-shikulu-bantu |
| 129 |  | SS Curator's Cut | SteveStrange | Future House | 4:35 | 0/2 | 0.18 |  | https://audius.co/SteveStrange/ss-curators-cut |
| 130 | Upbeat | Festival Lights | SLAVA | Electronic | 2:33 | 0/1 | 0.02 |  | https://audius.co/IAM_SLAVA/festival-lights |
| 130 | Energizing | Big L Freestyle v2 ( Moves like jagger remix ) | LUI | Hip-hop/rap, R&b/soul, Dance-pop, Electropop, Disco | 2:35 | 0/2 | 0.15 |  | https://audius.co/luiwrites/big-l-freestyle-v2-moves-like-jagger-remix |
| 130 | Energizing | Big L Freestyle v2 ( Moves like jagger remix ) | LUI | Hip-hop/rap, R&b/soul, Dance-pop, Electropop, Disco | 2:35 | 1/2 | 0.13 |  | https://audius.co/luiwrites/big-l-v1-moves-like-jagger-remix |
| 131 | Sensual | You Wish You Could Unsee It  | Hondro | Dance Pop | 3:55 | 1/1 | 0.05 |  | https://audius.co/Hondro/you-wish-you-could-unsee-it-heard-both-sides-mix-1 |
| 132 | Sophisticated | Azul Verde Plasma | Yoshiro Mare | Techno | 4:36 | 0/1 | 0.11 |  | https://audius.co/YoshiroMare/azul-verde-plasma |
| 133 | Aggressive | Taji Kamikaze- Cyber money edm | Cannon Jones973 | Future House | 3:43 | 1/2 | 0.04 |  | https://audius.co/CannonJones973/taji-kamikaze-cyber-money-edm |
| 133 | Cool | Fue, Now Go (Original Mix)  | Yoshiro Mare | Techno | 4:48 | 0/2 | 0.02 |  | https://audius.co/YoshiroMare/fue-now-go-original-mix |
| 134 | Energizing | Fall Thru Me | GeEk MyTh | Electronic | 2:46 | 1/1 | 0.01 |  | https://audius.co/geekmyth/fall-thru-me |
| 139 | Peaceful | Eternity | Stormbourne | Ambient, Cinematic, Electronic | 3:24 | 0/1 | 0.10 |  | https://audius.co/Stormbourne/eternity |
| 140 | Gritty | ENTER THE META WITHIN | GeEk MyTh | Electronic | 3:27 | 1/2 | 0.05 |  | https://audius.co/geekmyth/enter-the-meta-within-1 |
| 140 | Energizing | UVR Anthem  1 | BetterCallZaal | Electronic | 3:09 | 1/2 | 0.34 |  | https://audius.co/bettercallzaal/uvr-anthem-1 |
| 140 | Defiant | Out of Your League | AporkALYPSE Now | Electronic | 4:16 | 1/2 | 0.03 |  | https://audius.co/AporkALYPSE78/out-of-your-league |
| 140 | Fiery | With a Z (THE REMIX) | AporkALYPSE Now | Electronic | 3:54 | 3/4 | 0.25 |  | https://audius.co/AporkALYPSE78/with-a-z-the-remix |
| 140 | Energizing | UVR Anthem 2 | BetterCallZaal | Electronic | 3:30 | 0/1 | 0.01 |  | https://audius.co/bettercallzaal/uvr-anthem-2 |
| 140 | Easygoing | Like the Wind | AporkALYPSE Now | Electronic | 3:41 | 0/1 | 0.03 |  | https://audius.co/AporkALYPSE78/like-the-wind |
| 140 | Gritty | slap ya momma | AporkALYPSE Now | Electronic | 2:45 | 2/2 | 0.07 |  | https://audius.co/AporkALYPSE78/slap-ya-momma |
| 141 | Sophisticated | Before the Applause | AporkALYPSE Now | Electronic | 4:06 | 1/1 | 0.06 |  | https://audius.co/AporkALYPSE78/before-the-applause |
| 141 | Easygoing | Pretty LSD Dreams | GeEk MyTh | Electronic | 3:01 | 1/3 | 0.27 |  | https://audius.co/geekmyth/pretty-lsd-dreams |
| 141 | Energizing | Trippy | r3plic4nt | Electronic | 2:39 | 2/4 | 0.22 |  | https://audius.co/shawnsporter/trippy |
| 142 | Cool | Messiah Solana- Taji Kamikaze | Cannon Jones973 | Electronic | 3:29 | 3/3 | 0.28 |  | https://audius.co/CannonJones973/messiah-solana-taji-kamikaze |
| 145 | Upbeat | Glitch | RJ | Tech House | 2:43 | 1/3 | 0.25 |  | https://audius.co/Harmonyhub/glitch |
| 145 | Empowering | Fuck yo feelingZ  | GodclouD | Electronic | 3:08 | 19/28 | 10.15 |  | https://audius.co/GodclouD/fuck-yo-feelingz |
| 145 | Empowering | IMAN AFRIKAH - ID FLEX | IMan Afrikah | Dancehall | 4:13 | 0/1 | 0.13 |  | https://audius.co/IManAfrikah/iman-afrikah-id-flex |
| 146 |  | Repeating (Hardcore Break Mix) | r3plic4nt | Electronic | 2:13 | 0/1 | 0.05 |  | https://audius.co/shawnsporter/repeating-hardcore-break-mix |
| 156 |  | BetterCallZaal by IMan Afrikah | The ZAO | Electronic | 2:22 | 1/1 | 0.01 |  | https://audius.co/thezaodao/bettercallzaal-by-iman-afrikah |
|  | Empowering | Eterno El Mar  | Yoshiro Mare | Techno | 4:17 | 0/1 | 0.01 |  | https://audius.co/YoshiroMare/eterno-el-mar |


## House mix 01: the one-hour set

16 tracks, 52 minutes of audio before mixing, BPM order 112 to 128, one track per artist. Picked from the A-list by genre first, then wins and money behind the song. All links play in MixZ.

| # | Start | BPM | Song | Artist | Genre | Len | Wins/Battles | Vol SOL | AI tag | Link |
| --: | --: | --: | --- | --- | --- | --: | --: | --: | --- | --- |
| 1 | 0:00 | 114 | SEVER | r3plic4nt | Electronic | 3:47 | 0/5 | 0.92 |  | https://audius.co/shawnsporter/sever |
| 2 | 3:47 | 115 | WHO CUT THE LIGHTS | BennyJ504 | House | 4:32 | 2/3 | 0.16 |  | https://audius.co/BennyJ504WaveWarz/who-cut-the-lights |
| 3 | 8:19 | 115 | IMAN AFRIKAH - RUDE BOY | IMan Afrikah | Dancehall | 3:02 | 1/3 | 0.01 |  | https://audius.co/IManAfrikah/iman-afrikah-rude-boy |
| 4 | 11:21 | 120 | Is This Real | GeEk MyTh | Electronic | 3:13 | 2/2 | 0.17 |  | https://audius.co/geekmyth/is-this-real |
| 5 | 14:34 | 120 | TWICE Demo | LUI | R&B/Soul | 3:16 | 2/3 | 0.21 |  | https://audius.co/luiwrites/twice-demo |
| 6 | 17:50 | 120 | So High | Stilo World | Pop | 3:17 | 2/7 | 0.14 |  | https://audius.co/dopestilo/so-high |
| 7 | 21:07 | 120 | 100z | OxQuan | World | 4:06 | 1/10 | 0.39 |  | https://audius.co/_0xQuan/100z |
| 8 | 25:13 | 120.5 | 3.Emotional Waves | Kate Murphy | R&B/Soul | 3:55 | 1/1 | 0.64 |  | https://audius.co/KateMurphy90/3emotional-waves |
| 9 | 29:08 | 122 | OldWavez *NIGHT* Edition x Hurric4n3Ike | Hurric4n3Ike | R&B/Soul | 2:05 | 3/4 | 0.10 |  | https://audius.co/Hurric4n3Ike/oldwavez-night-edition-x-hurric4n3ike |
| 10 | 31:13 | 122 | GodclouD - “GOING ROGUE” | GodclouD | Experimental | 3:26 | 1/2 | 0.57 |  | https://audius.co/GodclouD/godcloud-“going-rogue” |
| 11 | 34:39 | 123 | wondering_demov2 | 𝙓𝙏𝙞𝙣𝙘𝙏 | Electronic | 2:08 | 1/2 | 1.49 |  | https://audius.co/XTincT_official/wondering_demov2 |
| 12 | 36:47 | 125 | WaveWarZ, the electric vibez | BetterCallZaal | Electronic | 2:59 | 18/49 | 6.11 | yes | https://audius.co/bettercallzaal/wavewarz-the-electric-vibez |
| 13 | 39:46 | 125 | GODCLOWN | KLIPPY | Electronic | 1:42 | 1/1 | 0.04 |  | https://audius.co/KLIPPY/godclown |
| 14 | 41:28 | 126 | Dile Viento (Original Mix) | Yoshiro Mare | Deep House | 3:42 | 2/3 | 0.11 |  | https://audius.co/YoshiroMare/dile-viento-original-mix |
| 15 | 45:10 | 126 | Delicious Desires | Stormbourne | Experimental | 3:39 | 3/4 | 0.63 |  | https://audius.co/Stormbourne/delicious-desires |
| 16 | 48:49 | 127 | Dubbin You Down | AporkALYPSE Now | Electronic | 3:03 | 0/1 | 0.03 |  | https://audius.co/AporkALYPSE78/dubbin-you-down |

## How to use it

1. IMan: load the A-list links into MixZ (they are Audius links, MixZ already plays Audius), start at 115 to 118 BPM with WHO CUT THE LIGHTS, run the 120 to 124 block, land the 126 to 128 block at the peak, one hour. Post the mix link in DEVZ.
2. Zaal, for the humans side of the AI vs HumanZ battle: the AI-tagged songs that win are srchappell's (24 tagged, 59 percent win rate) and the WaveWarZ anthem; the human edge in the data is R&B and Electronic, not rap, and songs with money behind them (GodclouD, Cannon Jones) win more because the chart decides the split.
3. The wider 232-song shortlist (`house-wavewarz-2026-11-12.md`) is the pool for a second mix.

## Sources

- wavewarz.info/api/public/battles (limit 200, offset paging) and /api/public/stats, 12 Nov 2026.
- api.audius.co/v1/resolve and /v1/tracks/{id}, app_name zaomixz, 12 Nov 2026.
- Related ZAOresearch: 2041 (trader economy), 2472 (MixZ sets), 2479 (ARIatHOME), 2483 (Generant).
