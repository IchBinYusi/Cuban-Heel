# CUBAN HEEL (구 KUBAN HILL) — 패치노트 (Patch Notes)

---

## `v0.3.3-alpha` (2026-12-21)

> 상세 문서 / Details — [PatchNotes/v0.3.3-alpha.md](./PatchNotes/v0.3.3-alpha.md)

- **9종 무기 통합·최종 개명 / 9-weapon consolidation & renaming** — 1모델=1무기 원칙으로 비신화 리피터→더스트메이커, 코치건→하이 눈으로 통합하고, 트윈팽→페퍼박스, 던→데이브레이크(Daybreak), 롱홀→파우더케그(Powderkeg)로 개명했습니다. 기존 신화 무기는 고유 이름·옵션을 보존합니다. / Consolidated non-mythic Repeater→Dustmaker and Coachgun→High Noon, renamed Twin Fangs→Pepperbox, Dawn→Daybreak, Longhaul→Powderkeg, while preserving existing Mythic weapons as an exception.
- **페퍼박스·파우더케그·유도 로켓 / Pepperbox, Powderkeg & guided rockets** — 페퍼박스를 단일 3점사로 개편하고 파우더케그 속도(32→58m/s)·신규 발사/폭발음 6종과 데드아이/피날레 3D 유도 로켓(표적 사망 시 직진 폭발, 협소 지형 직선 폴백)을 적용했습니다. / Reworked Pepperbox into a single 3-round burst pistol, boosted Powderkeg speed (32→58m/s) with 6 new SFX, and added 3D homing rockets for Deadeye and Finale.
- **아킴보 스팀팩·래틀러·표식 / Akimbo Stimpak, Rattler & mark** — 아킴보 우클릭을 스팀팩(3.5초·초당 6% 회복·탄 소모 0·쿨다운 14초)으로 교체하고 래틀러 양손 발사 버그, 표식 중앙 이동, 지옥불 심판관 0발 버그를 수정했습니다. / Replaced Akimbo RMB with Stimpak (3.5s, 6% max HP/s, zero ammo cost, 14s CD), fixed Rattler dual-fire, centered the mark, and fixed the Hellfire Judge 0-round bug.
- **근접·로프번·선다우너 / Melee, Ropeburn & Sundowner** — 마우스 측면 하단 버튼 근접(WebGL 뒤로가기 차단), 로프번 당기기/돌진 직후 자동 근접 연계(확정 치명타 + 최대 체력 비례 15%/보스 5%), 선다우너 지향사격 정확도 상향을 반영했습니다. / Added mouse side-button melee (with WebGL Back guard), Ropeburn auto melee follow-ups (guaranteed crit + 15%/5% max HP), and Sundowner hip-fire accuracy buffs.
- **UI·살롱·인벤토리·특전·설정 / UI, saloon, inventory, perks & settings** — 살롱 3D 특전 게시판 제거, 무기고(`Tab`) 헌터 프로필 및 특전 카드 개편, 전투 중 특전 교체(쿨다운 보존으로 악용 차단), 인벤토리 가로 우선·대형 3D 프리뷰·우클릭 이동·전설/신화 2단계 분해 확인, 설정 10개 자동 저장을 반영했습니다. / Removed the saloon perk board, redesigned Armory (`Tab`), enabled mid-combat perk switching with preserved cooldowns, upgraded inventory previews/RMB transfer/2-step high-rarity salvage, and strengthened settings auto-save.

---

## `v0.3.2-alpha` (2026-12-21)

> 상세 문서 / Details — [PatchNotes/v0.3.2-alpha.md](./PatchNotes/v0.3.2-alpha.md)

- **로프번 특전 / Ropeburn perk** — 우클릭 올가미(고정 앵커 이동·소형 적 끌기·헤비/보스 돌진 발차기), Q 다이너마이트(공중 폭파·자해 없음), 해금 기술 5종, 공중 폭격 궁극기를 추가했습니다. 평지 충격파 오발동, 보스 래치 스턴(0.15초), 트윈팽 HUD 오안내를 고쳤습니다. / Added the RMB lasso, Q dynamite (air detonation, no self-damage), 5 skills, and the Air Raid ultimate. Fixed flat-zip shockwaves, boss latch stun (0.15s), and TwinFangs HUD hints.
- **무기 1자루 장착·비상탄 / Single weapon slot & emergency ammo** — 장착 슬롯을 1칸으로 줄이고 구 3슬롯·100개 초과 보관함을 무손실 이전했습니다. 탄 고갈 시 비상탄을 지급하고, 패배 시 확보 무기를 먼저 재장착합니다. / Reduced equipped slots to 1 with lossless legacy migration, added dry-ammo emergency supply, and re-equip banked guns before granting a starter on loss.
- **인벤토리·UI 간소화 / Simplified UI** — I 창의 비교·72 HP·상시 설명을 제거하고 권총류를 2×1(회전 가능)로 맞췄습니다. 무기 세부 스펙은 호버 툴팁으로만 보입니다. / Removed I-window comparisons, 72 HP, and permanent hints; pistols are now 2×1 rotatable; full weapon stats moved to hover tooltips.
- **단층 살롱 / Single-story saloon** — 2층·계단을 제거하고 목조 트러스·소품·조명으로 밀도를 채웠습니다. 1.4배 수배 게시판을 정면에 배치하고 클릭 영역을 맞췄습니다. / Removed the mezzanine and stairs, added trusses and props, and centered a 1.4× wanted board with aligned click zones.
- **헤비 3종 머신건 / Heavy MGs** — 오버타임(훑는 연사)·레일브레이커(무거운 점사)·갤로우즈(빠른 짧은 연사)에 그레이브디거를 장착하고 예고 링·예광탄·취소 처리를 추가했습니다. / Equipped all three heavies with Gravedigger MGs, muzzle warnings, tracers, and full cancel paths.
- **래틀러 / Rattler** — 장전을 2.05초로 늘리고 개머리판 가시화와 측면 탄창 파지를 적용했습니다. / Extended reload to 2.05s, kept the stock visible, and changed the left hand to a side magazine grip.

---

## `v0.3.1-alpha` (2026-12-21)

> 상세 문서 / Details — [PatchNotes/v0.3.1-alpha.md](./PatchNotes/v0.3.1-alpha.md)

- **새 총 / New guns** — 대구경 리볼버 앤빌과 탄창식 로켓포 롱홀을 추가했습니다. 롱홀은 내 폭발 피해가 없고 로켓 점프가 됩니다. 살롱 러스티에게서 2로 주문합니다. / Added the Anvil heavy revolver and the Longhaul magazine rocket launcher (no self-damage, rocket jumps). Order them from Rusty with 2.
- **보스 / Bosses** — 크롬 보안관의 전깃줄, 와규네이터의 미사일 줄과 열리는 코어, 로데오 404의 두 번째 광선과 약점 노출. 공격마다 경고와 피하는 법을 표시합니다. / Sheriff live wires, Wagyu-nator missile lanes and exposed core, Rodeo 404's second beam and open snout, with clear warnings for every attack.
- **탄약·가방 / Ammo and backpack** — 탄약 보급함, 총을 보관하는 I 가방, Shift+클릭 이동, 신화 무기 옵션(폭발·흡혈·맹렬·이중사격). / Ammo depots, a backpack that stores guns, Shift+click transfers and Mythic options.
- **화면·손맛·소리 / Interface, feel and sound** — 모든 창을 특전 창 스타일로 통일. 피해 숫자 합치기, 공격 예고 유지, 큰 반동. 효과음 전면 교체(CC0·자체 합성), 설정 저장. / Every screen in the perk-board style, merged damage numbers, held attack warnings, punchier recoil, a full western sound remake and saved settings.
- **수정 / Fixes** — 공장 천장 게이트, 방어전 I 창, 승리 보상 손실, 데드아이 가방 총, 방어전 후 적 탄, 헤비 입구 정체를 고쳤습니다. 신속 장전 연사 버프와 슈퍼히어로 착지를 없앴습니다. / Fixed the factory-roof gate, the raid I window, lost victory rewards, Deadeye firing the stored gun, post-raid projectiles and stalled heavies. Removed the Fast Reload fire-rate bonus and the superhero landing.

---

## `v0.3.0.2-alpha` (2026-12-20)

> 상세 문서 / Details — [PatchNotes/v0.3.0.2-alpha.md](./PatchNotes/v0.3.0.2-alpha.md)

- **리볼버 / Revolvers** — 던, 더스트메이커, 리피터의 장전과 대기 동작을 v0.3.0으로 되돌렸습니다. / Dawn, Dustmaker and Repeater reloads and idle poses are back to v0.3.0.
- **효과음 / Sound** — 하이눈 발사음, 샷건 삽탄음, 선다우너 탄창 제거·삽입음을 교체했습니다(모두 CC0). / New High Noon gunshot, shotgun shell load and Sundowner magazine sounds (all CC0).

---

## `v0.3.0.1-alpha` (2026-12-20)

> 상세 문서 / Details — [PatchNotes/v0.3.0.1-alpha.md](./PatchNotes/v0.3.0.1-alpha.md)

- **특전 창 / Perk board** — 특전 창이 화면에 가려 멈춘 것처럼 보이던 문제를 고쳤습니다. 이제 I 스탯 창의 `특전 창으로 이동` 버튼으로 엽니다(살롱에서만 변경). / Fixed the perk board being hidden behind the game view. Open it from the I Stats window with `OPEN PERK BOARD` (changes in the saloon only).
- **장전 동작 / Reloads** — 탄창 무기는 오른쪽으로 기울여 탄창 옆면을 쥐고 교체합니다. 그레이브디거는 탄통을 기관부에 장착하고, 던은 장전문으로 한 발씩, 더스트메이커는 왼손으로 실린더를 잡고 장전합니다. 샷건 왼손목을 곧게 폈습니다. / Magazine guns cant right and grip the magazine by its side. Gravedigger mounts its box, Dawn loads through the gate one round at a time, Dustmaker's left hand works the cylinder, and the shotgun wrist is straight.

---

## `v0.3.0-alpha` (2026-12-19)

> 상세 문서 / Details — [PatchNotes/v0.3.0-alpha.md](./PatchNotes/v0.3.0-alpha.md)

- **업데이트 / Update (2026-12-19)** — 살롱에서 붉은 특전 게시판을 보고 F를 누르거나 Tab 무기고에서 열 수 있습니다. 첫 선택과 미사용 토큰을 알리는 표식을 추가했습니다. / Open the glowing saloon Perk Board with F or from the Tab Armory. A pulsing marker signals a first choice or unspent tokens.
- **사격과 보급 / Gunplay and supplies** — 전 총기 지향사격 탄 퍼짐을 줄이고 예비탄과 부족한 탄약 보급을 늘렸습니다. 더스트메이커 예비탄은 무제한입니다. / Tighter hip fire, larger reserves, adaptive ammo drops and unlimited Dustmaker reserve.
- **래틀러 / Rattler** — 탄약 부족 시 상자 보급량을 늘리고, 다른 총을 쓸 수 없는 방어전에서는 웨이브 사이에도 예비탄을 보충합니다. / Larger low-reserve crate pickups and limited between-wave relief when no backup gun is usable.
- **동작과 효과음 / Motion and audio** — 자동화기 탄창·장전 손잡이와 그레이브디거 급탄 벨트, 아킴보 교차 반동과 손별 장전, 샷건 삽탄 중단을 개선했습니다. 이동 중 재장전할 때 총이 조준점을 덜 가립니다. 총성·발걸음·타격음에 변화를 주고 음량을 조정했습니다. / Moving magazines, charging handles and Gravedigger belt, alternating Akimbo recoil, staggered reloads and interruptible shell loading. Reduced sway when reloading on the move. Rebalanced the mix and varied gunshots, steps and impacts.
- **안정성 / Stability** — 특전 연출과 궁극기의 일시 정지, 피날레 중 사망, 웹 저장 복구와 저장 실패 시 장비·SC 처리를 수정하고 첫 출격 부하를 나눴습니다. / Fixed pause and death handling for perks, recovery of web saves and failed inventory transactions. Spread the first deployment work across frames.

- **특전 / Perks** — 살롱 특전 게시판에서 데드아이와 아킴보 중 하나를 골라 장착합니다(살롱에서 무료 교체). 5레벨마다 장착 특전의 토큰을 받고, 기술 다섯 개를 해금하면 맨 위의 궁극기가 열립니다. 해금한 기술은 흰 문양이 붉게 타오릅니다. / Pick Deadeye or Akimbo on the saloon perk board and switch for free in the saloon. Every fifth level grants a token to the equipped perk, five skills open the ultimate at the top, and unlocked skills burn from white to red.
- **아킴보 대상 / Akimbo guns** — 권총류와 래틀러, '무기 확장' 해금 시 샷건. / Pistols and the Rattler; shotguns with Weapon Expansion.
- **웹 저장 / Browser saves** — 같은 브라우저에서 업데이트 후에도 진행 상황이 이어지고, 브라우저에 남은 이전 버전 기록은 가장 최근 것을 찾아 복구합니다. / Progress carries across updates in the same browser, and the newest earlier-version save still in the browser is recovered.
- **신규 무기 / New guns** — 돌격소총 선다우너, 벨트 기관총 그레이브디거, 그리고 아킴보가 가능한 기관단총 래틀러를 추가했습니다. / Added the Sundowner assault rifle, belt-fed Gravedigger LMG and Akimbo-compatible Rattler SMG.
- **궁극기 / Ultimates** — 피날레는 탄약 없이 연달아 사격하며, 트위스터는 전방 연사에 360° 사격을 더합니다. / Finale fires without spending ammo, and Twister adds a 360° sweep to the cone volley.
- **조작과 저장 / Controls and saves** — 발차기는 V, 우클릭은 특전 또는 트윈팽의 썬더입니다. 기존 레벨 보상은 데드아이 토큰으로 지급합니다. / Kick with V. RMB uses the equipped perk or TwinFangs Thunder. Existing level milestones grant Deadeye tokens.
- **안정성과 밸런스 / Stability and balance** — 첫 출격 리소스 미리 불러오기, 와규네이터 마지막 광폭화 단축(29%에서 시작, 받는 피해 +14%), 하이눈 앞손잡이 손가락 윤곽 개선. / Combat assets preload for a smoother first deployment, Wagyunator's final enrage is shorter (starts at 29% HP, +14% damage taken), and the High Noon forend grip is clearer.

---

## `v0.2.1-alpha` (2026-12-19)

> 상세 문서 / Details: **[PatchNotes/v0.2.1-alpha.md](./PatchNotes/v0.2.1-alpha.md)**

- **전투 HUD / Combat HUD** — 무기 비교를 조준점 아래로 옮기고 비교 색상을 선명하게 바꿨습니다. 레벨 바 위에 버프 아이콘을 추가하고 금고 잔액 자리에 현재 스탯을 표시합니다. 초상화에 어두운 3D 배경을 넣고 데드아이 키 표기는 `Q`로 간소화했습니다. / Weapon comparisons sit below the crosshair with clearer colors. Buff icons appear above the level bar, and live stats replace the bank balance in combat. The portrait has a dim 3D backdrop, and the Deadeye key label reads `Q`.
- **무기고 / Armory** — 무기 슬롯을 드래그하거나 화살표로 정렬하고, 살롱에서 장착 무기를 교체하거나 보관할 수 있습니다. / Drag or use arrows to reorder weapons. Swap or stash equipped weapons in the saloon.
- **던 장전 / Dawn reload** — 여섯 발 장전은 약 4.9초로, 한 발씩 넣는 동작이 느리고 묵직해졌습니다. 방아쇠로 장전을 중단할 수 있습니다. / A full six-round reload takes about 4.9 seconds with a slower, weightier rhythm. The trigger can still interrupt it.
- **전리품 / Loot** — 상위 등급은 더 드물고 신화는 매우 희귀해졌습니다. / Higher tiers are rarer, and Mythic is extremely rare.

---

## `v0.2.0-alpha` (2026-12-18) — Payday

> 상세 문서 / Details: **[PatchNotes/v0.2.0-alpha.md](./PatchNotes/v0.2.0-alpha.md)**
>
> - **원정 보고서 / Expedition Report**: 성공·실패 정산, 전투 통계, 보너스, 경험치와 레벨업, 보스 전리품 상자. 중복 지급 없음. / Success and failure settlement, combat stats, bonuses, XP and level-ups, boss spoils crates. Never pays twice.
> - **미스터리 상자 / Mystery Crates**: 1개 900 SC, 5개 4,050 SC. 확률 공개, 확정 보상(10개 안에 영웅 이상, 40개 안에 전설 이상). / 900 SC each or 4,050 SC for 5. Odds shown; guaranteed Epic within 10, Legendary within 40.
> - **경제 / Economy**: 업그레이드·설계도 가격 약 2.5~3배. / Upgrade and blueprint prices up about 2.5–3×.
> - **UI**: 메뉴와 팝업 창을 굵직한 인디 스타일로 다시 디자인, 창 애니메이션과 효과음. 상자·무기·초상화는 2D 그림 대신 3D 모델에 도트 필터를 입혀 표시. / Menus and popups redesigned in a bold indie style, with animation and sound. Crates, weapons and portraits are now 3D models with a pixel filter instead of 2D art.
> - **버그 / Bugs**: 33건 수정(높음 8). / 33 fixed (8 high severity).
> - **검증 / Verified**: 격리 Play Mode 4,145개 검사 실패 0건, Roslyn **`EXIT 0`**.

---

## `v0.1.9-alpha` (2026-12-18) — Loading Gate

> 상세 문서 / Details: **[PatchNotes/v0.1.9-alpha.md](./PatchNotes/v0.1.9-alpha.md)**
>
> - **던 장전 / Dawn reload**: 로딩 게이트 방식으로 한 발씩 장전합니다(6발 0.9초, 2발 0.42초). 장전 중 쏘면 넣은 탄까지 쏠 수 있고, 장전이 끊겨도 넣은 탄은 남습니다. / Loading-gate reload, one round at a time (6 rounds in 0.9 s, 2 in 0.42 s). Fire mid-reload with the rounds already in; loaded rounds stay if the reload is interrupted.
> - **장전음 / Reload sounds**: 묵직한 쇳소리 8종. / 8 heavy steel sounds.
> - **검증 / Verified**: 격리 Play Mode 218개 항목 실패 0건, Roslyn **`EXIT 0`**.

---

## `v0.1.8-alpha` (2026-12-18) — Hard Hitter

> 상세 문서 / Details: **[PatchNotes/v0.1.8-alpha.md](./PatchNotes/v0.1.8-alpha.md)**
>
> - **타격감 / Hit feedback**: 명중(주황)·치명타(노랑)·처치(빨강, 크게) 표시와 명중·처치 소리. / Amber hit, yellow crit and large crimson kill markers, plus hit and kill sounds.
> - **던 / Dawn**: 피해 120, 최대 3명 관통. / 120 damage, pierces up to 3 enemies.
> - **보스 / Bosses**: 체력 2.5배. / 2.5× HP.
> - **기타 / Other**: 슈퍼히어로 랜딩은 10m 이상에서만, 데드아이 번개 제거, 수배판 홀로그램이 떠 보이던 버그 수정. / Superhero landing only at 10 m or higher, Deadeye lightning removed, floating wanted-board hologram fixed.
> - **검증 / Verified**: 격리 Play Mode 0건 실패, Roslyn **`EXIT 0`**.

---

## `v0.1.7.1-alpha` (2026-12-18) — v0.1.7 fix

> 상세 문서 / Details: **[PatchNotes/v0.1.7.1-alpha.md](./PatchNotes/v0.1.7.1-alpha.md)**
>
> - **샷건 / Shotgun**: 전투 자세만 사용(편한 자세는 꺼 두고 코드는 남김), 총을 약 8cm 당겨서 엄지손가락까지만 보이게. / Combat pose only (relaxed pose switched off, code kept); the gun is pulled back about 8 cm so the view ends at the thumb.
> - **검증 / Verified**: 격리 Play Mode 99개 항목 0건 실패, Roslyn **`EXIT 0`**.

---

## `v0.1.7-alpha` (2026-12-18) — Red Eye

> 상세 문서 / Details: **[PatchNotes/v0.1.7-alpha.md](./PatchNotes/v0.1.7-alpha.md)**
>
> - **1인칭 / First person**: 원래의 기계팔·사람 팔 복구, 총은 오른쪽 아래에서 조준점을 향함, 팔꿈치를 굽힌 자세, 낮은 장전, 샷건 전투·편한 자세. / Original mechanical and human arms are back; the gun sits low right and points at the crosshair; bent elbows; low reloads; shotgun combat and relaxed holds.
> - **데드아이 / Deadeye**: 준비되면 산호빛 빨강과 번개, 탄약 부족은 회색·빨강 깜빡임. / Coral red with crackling lightning when ready; grey/red flicker when out of ammo.
> - **초상화 / Portrait**: 3D 모델을 실시간 도트 렌더링, 고개 돌리기·목 풀기, 피격 반응. / Live 3D pixel bust that turns its head, stretches its neck and reacts to hits.
> - **검증 / Verified**: 격리 Play Mode 0건 실패, Roslyn **`EXIT 0`**.

---

## `v0.1.6-alpha` (2026-12-18) — Iron Grip

> 상세 문서 / Details: **[PatchNotes/v0.1.6-alpha.md](./PatchNotes/v0.1.6-alpha.md)**
>
> - **1인칭 그립 / FPS grip**: 손가락이 손잡이를 감싸고, 팔뚝이 오른쪽 아래에서 약 42°로 올라옴, 양손 같은 장갑. / Fingers wrap the grip, the forearm rises from the bottom right at ~42°, matching gloves.
> - **데드아이 / Deadeye**: 가장 가까운 적부터 표적. / Nearest enemies first.
> - **장전 / Reloads**: 더스트메이커 모델 무기 전체에 새 실린더 장전, 샷건 장전을 새로 제작. / New cylinder reload on every Dustmaker-model gun; rebuilt shotgun reloads.
> - **착지 / Landing**: 높은 곳에서 떨어지면 슈퍼히어로 착지와 화면 흔들림. / Superhero landing and screen shake after big drops.
> - **수배판 / Wanted board**: 커서 방식, 공략 문구 삭제, 포스터 2:3 비율. / Cursor, no enemy tips, posters at 2:3.
> - **기타 / Other**: Pretendard 글꼴, 다음 구역 길목의 초록 박스 제거. / Pretendard font; green box on the path to the next area removed.
> - **검증 / Verified**: 격리 Play Mode 0건 실패, Roslyn **`EXIT 0`**.

---

## `v0.1.5-alpha` (2026-12-18) — Hard Light

> 상세 문서 / Details: **[PatchNotes/v0.1.5-alpha.md](./PatchNotes/v0.1.5-alpha.md)**
>
> - **수배판 / Wanted board**: 팝업 대신 조준해서 좌클릭이나 F로 누르는 홀로그램 패널. / In-world hologram panel: aim and press LMB or F, no popup.
> - **러스티 / Rusty**: 키 1.62m → 2.22m, 바 상판이 허리 높이. / 1.62 m → 2.22 m, counter at his belt line.
> - **데드아이 눈 / Deadeye eye**: 한 가지 금색, 준비 완료 연출 0.96초, 2.5초마다 깜빡임, 더 부드러운 움직임. / One gold, 0.96 s ready sequence, blink every 2.5 s, smoother motion.
> - **옥상 / Rooftop**: 보스 빌딩 옥상 투명벽 제거, 보이는 난간에만 막힘. / Invisible rooftop walls removed; only the visible parapets block you.
> - **검증 / Verified**: 격리 Play Mode 0건 실패, Roslyn **`EXIT 0`**.

---

## `v0.1.4-alpha` (2026-12-18) — Watchful Eye

> 상세 문서 / Details: **[PatchNotes/v0.1.4-alpha.md](./PatchNotes/v0.1.4-alpha.md)**
>
> - **데드아이 로고 / Deadeye logo**: 쿨타임이 끝나면 눈을 깜빡이고 해골 눈동자로 좌우를 살핌. 준비된 동안 4초마다 깜빡임. / Blinks and scans left-right when the cooldown finishes; blinks every 4 s while ready.
> - **검증 / Verified**: 격리 Play Mode 0건 실패, Roslyn **`EXIT 0`**.

---

## `v0.1.3-alpha` (2026-12-18) — Last Call

> 상세 문서 / Details: **[PatchNotes/v0.1.3-alpha.md](./PatchNotes/v0.1.3-alpha.md)**
>
> - **데드아이 / Deadeye**: 보스 → 한 방 처치 가능한 적 → 헤비 → 일반 적 순서로 표적을 잡고 쏨, 쿨타임 숫자 제거. / Targets bosses → killable enemies → heavies → regulars, in lock and fire order; no cooldown digits.
> - **시작 무기 / Start**: 새 세이브는 더스트메이커만 지급(기존 세이브 유지). / New saves start with only the Dustmaker; existing saves unchanged.
> - **동작 / Animation**: 주먹을 새로 만듦(당기기, 어깨로 지르기, 타격 정지), 더스트메이커·던 장전(실린더 열기, 탄피 배출, 스피드로더, 해머). / Rebuilt punch (chamber, shoulder drive, hit-stop); Dustmaker and Dawn cylinder reload with casings, speedloader and hammer.
> - **러스티 / Rusty**: 바 뒤에서 잔 닦기·바 닦기, 인사. / Polishes glasses, wipes the bar and waves.
> - **맵 / Map**: 보스 빌딩 비상계단 투명벽 제거, 보이는 난간만 막음. / Invisible walls removed from the boss tower fire escape; only the visible railings block you.
> - **타이틀 / Title**: "RETRO EDITION" 문구 제거, 버전만 표시. / Version only.
> - **검증 / Verified**: 격리 Play Mode 79개 항목 0건 실패, Roslyn **`EXIT 0`**.

---

## `v0.1.2-alpha` (2026-12-18) — Grit & Steel

> 상세 문서 / Details: **[PatchNotes/v0.1.2-alpha.md](./PatchNotes/v0.1.2-alpha.md)**
>
> - **데드아이 / Deadeye**: 18초 쿨타임 스킬(처치 −1.5초, 헤비 −3초, 치명타 −0.5초, 보스 체력 10%당 −4초), 눈동자 속 해골 로고가 차오름, 탄약 없으면 팝업 대신 로고 깜빡임. / 18 s cooldown skill with kill refunds, a filling skull-eye logo, and a logo blink instead of the no-ammo popup.
> - **이펙트 / FX**: 카툰 도트 이펙트를 모두 제거하고 총구 화염, 탄착, 피와 기름, 적 탄환, 폭발, 경고, 아이템 강조를 거친 실사풍으로 새로 제작. / Every cartoony dot effect replaced with gritty muzzle flashes, impacts, blood and oil, enemy shots, explosions, warnings and pickup glows.
> - **밝기 / Brightness**: 그림자 완화, 보조광, 주변광·노출 상승, 빌딩 내부 램프 강화(거의 검은 화면 비율 정유소 17%→5%). / Softer shadows, fill light, higher ambient and exposure, brighter tower lamps.
> - **발소리 / Footsteps**: 묵직한 철 바닥 발소리와 착지음, 박차 소리 30%(철 바닥에서는 없음). / Heavy steel steps and landings; spurs at 30% and silent on steel.
> - **전투 / Combat**: 처치 시 소량 탄약 드롭, 던 대미지 92→100과 치명타 확률 +15%p, 2발 탄창 무기는 0발일 때만 깜빡임. / Kill ammo drops, Dawn 92→100 damage and +15%p crit, 2-round guns blink only when empty.
> - **문구 / Prompts**: 상호작용 문구를 짧게 정리. / Short interaction prompts.
> - **검증 / Verified**: 격리 Play Mode 0건 실패, Roslyn **`EXIT 0`**.

---

## `v0.1.1-alpha` (2026-12-18) — Clear Sight

> 상세 문서 / Details: **[PatchNotes/v0.1.1-alpha.md](./PatchNotes/v0.1.1-alpha.md)**
>
> - **가시성 / Visibility**: 적 강조 옵션(기본 켜짐, 밝기와 청록 가장자리 빛, 안개 60% 감소), 바이옴 대비 조정, 그레인과 색수차 강도 절반. / Enemy Highlight option (on by default), per-biome contrast, half-strength grain and chroma.
> - **픽셀 모자이크 / Pixel Mosaic**: 270/360/480p 선택, 새 기본값 480p. / 270/360/480p choice, 480p is the new default.
> - **감도 / Sensitivity**: 타이틀 설정에도 슬라이더 추가, 최대 2.00, 첫 출격 안내. / Title-screen slider, max 2.00, first-deploy hint.
> - **무기 비교 / Weapon compare**: 장착 무기와 발견 무기를 나란히 비교, DPS와 사거리 우선, [G]로 펼치기, 무기고에도 적용. / Equipped vs found side by side, DPS and range first, hold [G] to expand, also in the Armory.
> - **후원 / Support**: 타이틀에 "개발자 후원하기" 버튼(Buy Me a Coffee). / "SUPPORT THE DEV" title button.
> - **검증 / Verified**: 격리 Play Mode 0건 실패, Roslyn **`EXIT 0`**.

---

## `v0.1.0-alpha` (2026-12-17) — Rooftop Run

> 상세 문서 / Details: **[PatchNotes/v0.1.0-alpha.md](./PatchNotes/v0.1.0-alpha.md)**
>
> - **옥상 보스전 / Rooftop bosses**: 바이옴별 3층 보스 빌딩(실내 층마다 적 3명), 13.2m 옥상 아레나. / Three-storey boss towers per biome with indoor floors and a 13.2 m rooftop arena.
> - **로딩 없는 이동 / Seamless stages**: 포탈 제거, 보스전 중 다음 마을을 5ms씩 미리 짓고 84m 협곡길을 걸어서 넘어감. / Portal removed; the next town streams in 5 ms slices and you walk there through an 84 m canyon road.
> - **높이감 / Verticality**: 턱 0.60m, 0.6–1.7m 짚고 오르기, 바이옴별 보행로·고원·캣워크. / 0.60 m steps, 0.6–1.7 m ledge mantle, boardwalks, mesas and catwalks.
> - **상시 몹 / Ambient enemies**: 보스 처치 전까지 12–20초마다 시야 밖 생성(동시 3–6). / Out-of-sight trickle every 12–20 s until the boss dies (3–6 alive).
> - **HUD·사운드 / HUD & sound**: 흰색 장탄수(2발 이하 빨간 깜빡임), 탈출구 리디자인, 적 공격음 18종, 배경음악 2곡과 음악 볼륨. / White ammo with a red low-ammo blink, extraction redesign, 18 enemy attack sounds, two music tracks with a Music slider.
> - **수정 / Fix**: 웹판 선인장 통과. / Web build cacti collision.
> - **검증 / Verified**: 격리 Play Mode 0건 실패, Roslyn **`EXIT 0`**.

---

## `v0.0.11-alpha` (2026-12-17) — English Edition

> 상세 문서 / Details: **[PatchNotes/v0.0.11-alpha.md](./PatchNotes/v0.0.11-alpha.md)**
>
> - **영어 버전 / English**: 한국어 환경이 아니면 영어로 시작(언어 선택은 저장·전환 가능), 섞여 있던 문구 정리, 영어 49개 문구 다듬기, 긴 영어 라벨 자동 축소. / Non-Korean systems start in English; mixed strings split; 49 English lines polished; long labels shrink to fit.
> - **헤비 팔 자세 / Heavy arms**: 레일브레이커·갤로우즈 워든 애니메이션을 월드 기준으로 다시 옮겨 "으쓱" 자세를 바로잡음. / RAIL-BREAKER and GALLOWS WARDEN re-targeted in world space; the raised-arm "shrug" is gone.
> - **검증 / Verified**: 격리 Play Mode 캡처, Roslyn **`EXIT 0`**.

---

## `v0.0.10-alpha` (2026-12-17) — 속도와 첫인상

> 상세 문서: **[PatchNotes/v0.0.10-alpha.md](./PatchNotes/v0.0.10-alpha.md)**
>
> - **이름**: 게임 이름을 **CUBAN HEEL**(쿠반 힐)로 변경. 새 고해상도 로고와 살롱 간판 적용.
> - **속도감**: 보병이 12m 밖에서 5.2m/s로 돌진하고, 총소리(26/32m)로 경계 적이 깨어나며, 플레이어를 놓쳐도 45m까지 추적. 보병 체력 72, 사격 간격 1.4–2.2초, 7m 근접 처치 시 +3 회복.
> - **대시**: 2회 충전(0.85초마다 1칸), 가장자리 전용 속도선(중앙 62% 비움, 최대 16%), 속도 시야각 +4°, 측면 기울기 1.4°.
> - **바닥 무기**: 3D 모델로 교체하고 등급별 윤곽선·빛기둥·링·입자로 강조. 보스 하이눈 보상도 3D 모델로 교체.
> - **메뉴**: 중앙 정렬 AAA 스타일, 키보드 탐색, 어둡게 고정한 살롱 배경과 주기적인 간판 깜빡임, 중앙 카드형 세부 창.
> - **1인칭 팔**: 명암 대비 보정이 어두운 색을 검정으로 잘라내던 문제 수정.
> - **웹 빌드 준비**: 나눔고딕 글꼴 포함, 웹에서 종료 버튼 숨김.
> - **검증**: 격리 Play Mode 통과, Roslyn **`EXIT 0`**, 금지 API 0건.

---

## `v0.0.9-alpha` (2026-12-17) — 한 발의 완성 (Astra 하스스톤급 타격감 1단계)

> 상세 문서: **[PatchNotes/v0.0.9-alpha.md](./PatchNotes/v0.0.9-alpha.md)**
>
> - **처치음**: 세 겹으로 재구성해 가장 큰 소리를 500ms → 40ms로 앞당김, 90ms 안의 여러 처치는 처치음 1회.
> - **히트스톱**: 일반 명중 없음 · 강한 명중 16 · 치명타 35 · 처치 45 · 치명타 처치 55 · 보스 처치 90ms, 근접 45 / 처형 70ms, 120ms 재발동 제한.
> - **카메라**: 명중했을 때만 피해량에 비례하는 별도 충격(발사 흔들림 감소).
> - **사망**: 맞은 방향으로 0.1~0.55m 밀림, 초과 피해 50% 이상이면 파편 파쇄.
> - **숫자/소리/HUD**: 탄성 있는 데미지 숫자, 치명타 `156!`, 경직 전용 철판음, 재장전 완료·데드아이 충전 펄스, 근접 명중/헛스윙 구분.
> - **검증**: 격리 Play Mode 12항목 통과, Roslyn **`EXIT 0`**, 금지 API 0건.

---

## `v0.0.8-alpha` (2026-12-17) — Astra 자문 반영: 진행 수치 · 맵 정체성 · 보상 신뢰도 · 첫 발 정확도 · 경직 피드백

> 상세 문서: **[PatchNotes/v0.0.8-alpha.md](./PatchNotes/v0.0.8-alpha.md)**
>
> - **진행 수치**: 레벨 비례 난이도를 레벨 3부터 완만하게(일반 체력 +3%/레벨) 적용해 강화 효과가 상쇄되지 않게 함.
> - **맵 정체성**: 러스트 캐니언은 드론 14, 레드 메사 정유소는 헤비 10으로 구성 차별화.
> - **보상**: 보스 현상금 즉시 금고 입금, 연습 습격 경험치 제거, 실크 줍기는 동전 소리, 하이눈 설계도까지 남은 SC 표시.
> - **사격**: 제자리 첫 발 퍼짐 0, 산탄 퍼짐 난수 분리, 산탄 벽 이펙트 최대 3개.
> - **경직**: 호박색 스파크 + 강철음 + "경직!" 태그.
> - **검증**: 격리 Play Mode 통과, Roslyn **`EXIT 0`**, 금지 API 0건.

---

## `v0.0.7-alpha` (2026-12-17) — 헤비 2종 · 캐서디식 데드아이 · 샷건 꺾임 장전 · 소용돌이 포탈 · 조준점/저체력 경고

> 상세 문서: **[PatchNotes/v0.0.7-alpha.md](./PatchNotes/v0.0.7-alpha.md)**
>
> - **신규 헤비 2종**: 레일브레이커(철탄 부채꼴·강한 방어), 갤로우즈 워든(플라즈마 점사) — 오버타임-9000과 번갈아 등장.
> - **데드아이 개편**: 처치로 충전(일반 12.5%, 헤비 25%, 보스는 피해량), 화면 중앙 원 없이 시야 안 적 전부 표식·락온, 하이눈 연출(석양빛·레터박스·허리 사격·패닝).
> - **하이눈 장전**: 총열 38° 꺾임, 탄피 배출, 왼손으로 탄 2발 장전 후 닫기.
> - **소용돌이 포탈**: 붉은 원판 → 전용 셰이더 포탈 + 빨려 드는 불씨 + 숨쉬는 조명.
> - **조준점/저체력**: 해상도 그대로 그리는 얇은 링, 체력 40% 미만 가장자리 붉은 번짐과 심장박동 펄스.
> - **검증**: 격리 Play Mode 통과, Roslyn **`EXIT 0`**, 금지 API 0건.

---

## `v0.0.6-alpha` (2026-12-17) — 맵 SVGA 레트로 필터 · 3D 소품 · 입체 구조물 · 1인칭 3D 고정

> 상세 문서: **[PatchNotes/v0.0.6-alpha.md](./PatchNotes/v0.0.6-alpha.md)**
>
> - **맵 레트로 필터**: 신규 `KubanHill/RetroWorld`(URP Lit과 같은 조명 + sRGB 기준 32단계 양자화 + 베이어 디더), 맵과 살롱의 불투명 머티리얼 전부 자동 변환.
> - **3D 소품**: 선인장·소 두개골·고어 더미·꼬챙이 해골 2D 카드 → 3D 로우폴리 (20곳).
> - **입체 구조물 5곳**: 더스트 타운 급수탑 전망대·광산 트레슬, 러스트 캐니언 사암 전망대·물탱크 트레슬, 레드 메사 분해탑(불꽃 굴뚝).
> - **1인칭 3D 고정**: 2D 도트 총은 3D 모델 파일이 없을 때만 나옴.
> - **검증**: 격리 Play Mode 통과, Roslyn **`EXIT 0`**, 금지 API 0건.

---

## `v0.0.5-alpha` (2026-12-17) — 세로 파지 · HUD 통합 · 몬스터 조정 · 도넛 조준점 · 픽셀 적 공격 이펙트

> 상세 문서: **[PatchNotes/v0.0.5-alpha.md](./PatchNotes/v0.0.5-alpha.md)**
>
> - **세로 리볼버 파지**: 손등이 위를 보던 파지를 손잡이 등판 축 회전과 엄지·검지 보정으로 수정(사격·재장전 포함), 하이눈 반동 28°→18°.
> - **HUD**: 무기 슬롯을 탄약 칸에 통합, 데드아이 전용 칸, 청록·시안 + 황동 레벨 바, 도넛 조준점, 흰색(명중)/빨간색(킬) 마커.
> - **몬스터 조정**: 이동속도 −20%, 보병 1.90m·헤비 2.05m·드론 0.92m·해마 0.85m, 비행 적 체력 하향(50/40), 선술집 문 확장 및 문틀 회피 보강.
> - **사격 판정**: 하이눈 탄환 합산(경직·회피·숫자), 하이눈 조준 보정, 원거리 비행 적 보정, 등 뒤 약점 관통 판정 수정, 데드아이 가림 표시.
> - **픽셀 적 공격 이펙트**: `KubanHill/RetroFX` 셰이더, 투사체 5종 레이어드 디자인, 가속 예고 링, 픽셀 폭발·빔.
> - **검증**: 격리 Play Mode 19항목 통과, Roslyn **`EXIT 0` (0 errors, 0 warnings)**, 금지 API 0건.

---

## `v0.0.4-alpha` (2026-12-16) — 파지 교정 · 리볼버 6발 · HUD 개편 · 레벨 난이도 · 3D 이펙트

> 상세 문서: **[PatchNotes/v0.0.4-alpha.md](./PatchNotes/v0.0.4-alpha.md)**
>
> - **1인칭 파지 교정**: "손등으로 쏘던" 리볼버·하이눈 파지 수정(+5.5cm 손바닥 파지, 하이눈 왼손 지지 위치 동기화), 전완 비틀림 제거.
> - **리볼버 계열 6발 고정**: 더스트메이커·던·리피터 `MagSize = 6`, 기존 세이브도 6발로 클램프.
> - **HUD 개편**: 탄약 아이콘 제거, 숫자 하나로 체력 표시(초록/주황/빨강), 오버워치식 데드아이 원형 게이지, 마인크래프트식 레벨/XP 바, 초상화 확대 & 와이퍼 효과 제거.
> - **레벨 비례 난이도 & 크기·히트박스**: 레벨이 오를수록 적/보스 체력·공격력 상승(상한 있음), 일반 몹 약 12~16% / 보스 약 23~27% 크기 상향, 히트박스·약점은 뼈대에 붙여 1:1 정합.
> - **3D 이펙트 전환**: 총구 화염·탄착·혈흔·폭발·적 투사체를 전부 로우폴리 3D 메시로 교체(메시·머티리얼 재사용, Low FX 연동).
> - **검증**: Play Mode 66개 항목 통과, Roslyn **`EXIT 0` (0 errors, 0 warnings)**, 금지 API 0건.

---

## `v0.0.3-alpha` (2026-12-15) — DOOM HUD · 3D 근접/회복 모션 · 탐험 맵 3종 & 적 밀도 2배

> 상세 문서: **[PatchNotes/v0.0.3-alpha.md](./PatchNotes/v0.0.3-alpha.md)**
>
> - **1인칭 팔·총기 비주얼 교정**: 2-Bone 어깨 재배치 IK로 흰 삼각형 스파이크 아티팩트 완전 제거, 하이눈 손바닥 지지 그립 교정, `KubanRetroSVGA3D.shader` 뷰모델 노출(`0.74`)·명암(`1.12`)·하이라이트 롤오프 추가로 총기 디테일 복원.
> - **100% 3D 1인칭 근접 & 버번 회복 모션**: 3D 모드에서 2D 도트 부츠/플라스크 오버레이 제거 → 44% 히트 프레임 3D 근접 스윕/타격 & 3D 패싯 버번 보틀 음용 애니메이션 구현.
> - **클래식 DOOM(1993) 하단 상태바 HUD & 사이버-웨스턴 타이틀 메뉴**: 하단 전체 폭 DOOM 상태바(중앙 반응형 헌터 머그샷, 탄약·체력·무기 슬롯·금고/가방) 및 우측 살롱 라이브 뷰 + 헌터 신상 기록(보스 3종 `청산/수배` 스탬프) 타이틀/일시정지 메뉴 적용.
> - **탐험 맵 바이옴 3종 & 적 밀도 2배 상향**: `쿠반 더스트 타운`(45명), `레드 메사 정유소`(47명), `러스트 캐니언 철도 기지`(47명) 구현 + 현상수배 게시판 `AUTO`/수동 맵 선택 + 맵별 12m 탈출 링 3곳·보조 목표 2곳·탄약 11·포션 14 배치.
> - **검수 & 컴파일**: 교차 검수(`_leftIK?.Hand` 널 가드 보강 포함) 및 Roslyn `csc.dll` **`EXIT 0` (0 errors, 0 warnings)**.

---

## `v0.0.2-alpha` (2026-12-15) — 전수 감사 30건 전면 개편 & 데드아이 탄약 연동

> 상세 문서: **[PatchNotes/v0.0.2-alpha.md](./PatchNotes/v0.0.2-alpha.md)**
>
> - **데드아이(`Q`) 장탄 수 연동**: 현재 무기 남은 장탄 수(`min(6, Ammo)`)만큼만 락온·발사 가능하며, 실제 발사된 표적 수만큼 탄창 차감(0발 시 쿨 반환, 전용 피해 100 기반 통일, 조준 원=락온 반경 일치).
> - **P0 치명 수정 (10건)**: 근접 처형 25% 이하 단일 제한, 출격 로드아웃 보존, 재장전 100ms 입력 버퍼, 로데오 404 빔/와규-네이터 미사일 판정·예고 일치, 유효 피해/산탄 합산 숫자, 현상금 경제(`900/1,250/1,500 SC`) & 무료품 분해 0원, 습격 영속화/원자적 정산, 사망 복귀 코루틴 취소, 탈출 12m 경계·유한 4웨이브.
> - **P1 게임플레이 개편 (14건)**: 더스트메이커/던 역할 분리, 관통 조준 일관성, 이동 거리 동기화 발소리/바빙, 분대 기억·측면 우회 AI, 공중 적 예고 2개 상한, 보스 벽 유도 보상 & 타원 아레나, 살롱 첫 시야/단계적 HUD, 동적 보조 목표 & 3계약 완주, 방어전 다중 침입로·수리 예산, 신화 무기 개편(`CrimsonTwins` 등), 상점 청사진 정상화.
> - **P2 폴리싱/성능 (6건)**: `v0.0.2-alpha` 버전 통일, 4:3/270p HUD 안전 레이아웃 & 편의 설정(`270p/360p`, Low FX), 원정 정산 카드(`[L]`), 경고 오디오 전용 슬롯, 14개 JPEG 알베도 `.jpg` 정규화(GUID 보존), 적 분리/모델 리그 캐싱 최적화 및 `[F9]` 성능 계측.
> - **교차 검수 & 컴파일**: Codex 교차 검수 7건 보완 및 Roslyn `csc.dll` **`EXIT 0` (0 errors, 0 warnings)**.

---

## `v0.0.1-alpha` (2026-12-15) — 첫 번째 알파 빌드

> 상세 문서: **[PatchNotes/v0.0.1-alpha.md](./PatchNotes/v0.0.1-alpha.md)**
>
> 녹슨 고철과 석양빛 먼지가 감도는 270p SVGA 레트로 사이버-웨스턴 FPS **KUBAN HILL**의 첫 알파 릴리스입니다.

### 신규 추가 (New)
- **신규 무기 — `던 (Dawn)` (`W04_Dawn.fbx`)**: 초장총열 흑단·은각인 싱글액션 정밀 매그넘 추가 (`[2]` 슬롯 지급, 6발, 높은 치명타 배율).
- **신규 캐릭터 — `신규 헌터 (Female)` (`mainFemale.fbx`)**: 55본 리깅 + 8종 애니메이션(`Idle/Walk/Run/Attack/Reload/Deadeye/Melee/Death`) 추가 및 타이틀 디버그 관람 모드 배치.
- **6축 스프링-댐퍼 1인칭 모션 엔진 (`KubanFPSViewmodel3D.cs`)**:
  - 위치(X/Y/Z) + 회전(Pitch/Yaw/Roll) 독립 Hooke's Law 스프링 물리(`Spring3`) 적용
  - 무기별 고유 사격 반동 충격 및 미세 오버슈트 복귀(더스트메이커 / 던 / 하이눈)
  - 낙하 속도에 비례한 착지 딥, 점프 리프트, 좌우 스트레이프 롤 기울기, 마우스 시선 관성(Sway), 8자 보행 바빙, 4박자 재장전 커브
- **23본 스켈레톤 손가락 관절 1인칭 팔**: 해부학적 로컬 굴곡 축 기반으로 손가락 꼬임을 제거하고 `Grip_Idle`, `Grip_Fire`, `Reload`, `Melee` 스켈레탈 클립 연동.
- **타이틀 메뉴 디버그 관람 모드**: 전체 3D 리깅 모델 1열 배치, 모션 전환(`[0~5]`), 해상도 전환(`[V]`), 10FPS/60FPS 토글(`[F]`), 회전(`[R]`).

### 전투 & 밸런스 개편 (Combat & Balance)
- **기본 로드아웃 정비**: 기본 무기를 **더스트메이커 (`[1]`)** + **던 (`[2]`)**으로 구성하고, **아킴보(Twin Fangs)**는 추후 스킬 전용으로 전환하기 위해 일반 로드아웃·드롭 풀에서 제외.
- **하이눈 (`W02_HighNoon`) 더블 배럴 샷건 개편**: 2발 탄창(`MagSize = 2`), 발당 8펠릿 × 20 데미지(최대 160, 잡몹 한방컷), 양손 파지 및 중절식 4박자 재장전 적용.
- **자동 장전 & 사망 시 탄약 보충**: 탄창 0발 시 `0.16초` 후 자동 재장전, 플레이어 사망·부활 시 보유 무기 탄창 전체 장전 및 예비탄 기본량 보충.
- **전 몬스터 플레이어 시야 기준 체격 통일**:
  - 일반 몹: 무법자 보병 `1.60m`, 오버타임-9000 `1.60m`, 드론 `0.72m`, 미니 해마 `0.65m`
  - 보스(플레이어 대비 약 `1.3배`): 크롬 셰리프 `2.08m`, 와규-네이터 `2.08m`, 로데오 404 `2.12m`
  - 살롱 바텐더 러스티: 바 카운터 비율에 맞춰 `1.62m` 조정
- **적 무기 & 행동 개편**:
  - 인간형 적 기본 무기를 **3D 하이눈 라이플 포즈**로 통일하고 실제 3D 총구(`MuzzlePoint`)에서 탄환·스파크 발사
  - **무법자 드론**: 자폭 돌진 제거 → 지면 위 `3.3~4.5m` 공중 선회 + `0.8초` 조준선 예고 후 하향 레이저 2연사 전용으로 변경

### 버그 수정 & 안정화 (Bug Fixes)
- **사망 시체 1초 소멸 & 피격음 끊김 근본 수정**: `BloodPoolDecal`의 MonoBehaviour 생성자 `MaterialPropertyBlock` 예외(`UnityException`) 제거, `DamageEnemy` 피격·처치 사운드 `try/finally` 보장, 오디오 풀 사격음 보이스 보호. 모든 적/보스 사망 후 `0.75~1.0초` 페이드아웃 뒤 `1.0초`에 정확히 소멸.
- **네모(`BoxCollider`) 히트박스 정합 & 초근접 명중 수정**: `BakeMesh` 스케일 측정 오차 수정, 모든 적 몸통 정중앙 기준의 넉넉한 트리거 `BoxCollider` 적용, 초근접 박스 내부 사격 원점 오버랩 판정(벽 관통 차단 가드 포함).
- **벽 뚫기 · 벽 뒤 어그로 · 몹 통과 버그 수정**: 벽 앞 점프(`VerticalVel`) 제거 및 `SteerAroundWalls` 우회 조향 추가, `CanSeePlayer()` 엄격한 시야(LOS) 어그로·공격 적용, 충돌 레이어 및 수평 분리로 몹↔플레이어·몹↔몹 통과 방지.
- **프로젝트 용량 정리**: 미사용 더미·중복 모델 시트·구버전 합성음·임시 산출물 약 `735 MB` 삭제.

### 검증 상태
- Unity `6000.7.0f1` (URP `17.7.0`) Roslyn `csc.dll` 전체 C# 컴파일 **`EXIT 0` (0 errors, 0 warnings)**
