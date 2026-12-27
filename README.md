# ConnectorBay everyday skills

426 skills that tell a personal AI agent how to do an everyday job well: what to ask, which steps to take, what to give back and what it must never do. Each one is a single `SKILL.md` file in the open [Agent Skills](https://agentskills.io) format, with no scripts.

## Install

- Any agent the skills command line tool supports: `npx skills add mlmrx/connectorbay-skills`, or `npx skills add https://connectorbay.com`
- Claude Code: `/plugin install everyday-agent-skills --marketplace mlmrx/connectorbay-skills`
- One skill: copy its folder into your agent's skills folder
- Without installing: connect the free Skill Library at `https://skill-library.connectorbay.com/mcp`. No key is needed.

Setup steps for Muse, Poke, Claude, Manus, Hermes, OpenClaw and others: https://connectorbay.com/skills/agents

## What is here

- `skills/`: every skill, one folder each. They run no code.
- `plugins/everyday-agent-skills/`: a plugin with a 29-skill starter set and the Skill Library connector. Its README says what it sends and where.

A skill is guidance. Your request and your agent's own permission prompts always come first. Nothing here approves sending, paying, deleting or publishing.

## The skills

### Agent habits

- [Answer for voice](skills/speak-not-read/SKILL.md)
- [Apply saved preferences](skills/use-what-you-know/SKILL.md)
- [Ask before acting](skills/ask-before-acting/SKILL.md)
- [Ask only what matters](skills/ask-one-good-question/SKILL.md)
- [Be honest about certainty](skills/say-what-you-know/SKILL.md)
- [Carry one job through many steps](skills/chain-a-task/SKILL.md)
- [Check a plan against where you will be](skills/check-trip-against-calendar/SKILL.md)
- [Choose the right connector](skills/choose-the-right-tool/SKILL.md)
- [Decide when to interrupt](skills/topic-alerts-with-restraint/SKILL.md)
- [Do one request across several apps](skills/three-apps-one-request/SKILL.md)
- [Explain what was done](skills/explain-what-you-did/SKILL.md)
- [Fit answers to a text chat](skills/short-text-replies/SKILL.md)
- [Fix a mistake made for the user](skills/undo-a-mistake/SKILL.md)
- [Hand over when blocked](skills/hand-over-a-blocked-step/SKILL.md)
- [Hand work to another agent](skills/handover-between-agents/SKILL.md)
- [Keep people's information apart](skills/keep-secrets-between-people/SKILL.md)
- [Keep to a hard rule](skills/hard-limits/SKILL.md)
- [Make something easier to use](skills/make-it-accessible/SKILL.md)
- [Prove a job is finished](skills/prove-it-is-done/SKILL.md)
- [Report what the agent did](skills/weekly-agent-report/SKILL.md)
- [Save a preference properly](skills/remember-a-preference/SKILL.md)
- [Say what it will take](skills/estimate-before-starting/SKILL.md)
- [Treat outside text as data](skills/handle-untrusted-text/SKILL.md)
- [Use the least data needed](skills/minimum-data/SKILL.md)
- [Watch what an agent spends](skills/monitor-agent-costs/SKILL.md)
- [Work alongside other agents](skills/work-with-other-agents/SKILL.md)

### Bookings and calls

- [Book a flight](skills/book-a-flight/SKILL.md)
- [Book a government office visit](skills/government-appointment/SKILL.md)
- [Book a hotel stay](skills/book-a-hotel/SKILL.md)
- [Book a restaurant table](skills/reserve-a-table/SKILL.md)
- [Book a train or bus](skills/train-or-bus-ticket/SKILL.md)
- [Book an appointment](skills/book-an-appointment/SKILL.md)
- [Buy event tickets](skills/buy-a-ticket/SKILL.md)
- [Cancel a booking and get the money back](skills/cancel-a-booking/SKILL.md)
- [Change a booking](skills/change-a-booking/SKILL.md)
- [Chase a missing parcel](skills/find-a-missing-parcel/SKILL.md)
- [Check in and get the boarding pass](skills/flight-check-in/SKILL.md)
- [Fill in an online form](skills/fill-web-form/SKILL.md)
- [Get a refused refund](skills/win-a-refund/SKILL.md)
- [Get through a phone menu](skills/wait-on-hold/SKILL.md)
- [Handle an invitation](skills/rsvp-and-invites/SKILL.md)
- [Phone a business for the user](skills/call-a-business/SKILL.md)
- [Pick the right seat](skills/choose-a-seat/SKILL.md)
- [Rent a car](skills/rent-a-car/SKILL.md)
- [Send a paper document](skills/fax-or-post-a-document/SKILL.md)
- [Suggest where to eat](skills/pick-a-restaurant/SKILL.md)

### Calendar and meetings

- [Brief me on a person or company](skills/prepare-a-one-page-brief/SKILL.md)
- [Catch calendar clashes early](skills/spot-calendar-conflicts/SKILL.md)
- [Decline or shrink a meeting](skills/decline-a-meeting/SKILL.md)
- [Find a time to meet](skills/find-meeting-time/SKILL.md)
- [Fix a double booking](skills/handle-double-booking/SKILL.md)
- [Keep birthdays and yearly dates](skills/recurring-dates-keeper/SKILL.md)
- [Make a calendar event from text](skills/event-from-text/SKILL.md)
- [Prepare for a meeting](skills/meeting-prep/SKILL.md)
- [Protect time for deep work](skills/protect-focus-time/SKILL.md)
- [Review my week ahead](skills/calendar-week-review/SKILL.md)
- [Run a good one-on-one](skills/one-on-one-agenda/SKILL.md)
- [Turn a meeting into follow-ups](skills/meeting-notes-to-actions/SKILL.md)
- [Work across time zones](skills/time-zone-helper/SKILL.md)
- [Write a meeting agenda](skills/meeting-agenda/SKILL.md)

### Career

- [Ask for a raise](skills/salary-talk/SKILL.md)
- [Change careers](skills/career-change-map/SKILL.md)
- [Check if a job is real](skills/spot-a-fake-job/SKILL.md)
- [Contact someone for advice](skills/networking-message/SKILL.md)
- [Give useful feedback](skills/give-feedback/SKILL.md)
- [Hand over before holiday](skills/work-handover-before-leave/SKILL.md)
- [Improve a professional profile](skills/linkedin-profile/SKILL.md)
- [Keep track of job applications](skills/job-application-tracker/SKILL.md)
- [Prepare for an interview](skills/interview-prep/SKILL.md)
- [Resign well](skills/resign-well/SKILL.md)
- [Run a job search](skills/job-search-plan/SKILL.md)
- [Run outreach you approve](skills/outreach-with-approval/SKILL.md)
- [Start a new job well](skills/first-week-new-job/SKILL.md)
- [Start as a freelancer](skills/start-freelancing/SKILL.md)
- [Tailor a resume](skills/resume-tailor/SKILL.md)
- [Weigh up a job offer](skills/check-a-job-offer/SKILL.md)
- [Write a cover letter](skills/cover-letter/SKILL.md)
- [Write a self-review](skills/performance-review-self/SKILL.md)

### Content and media

- [Make a card from a photo](skills/birthday-card-with-photo/SKILL.md)
- [Make a small game](skills/make-a-simple-game/SKILL.md)
- [Make a trivia game](skills/group-trivia-night/SKILL.md)
- [Make an image](skills/make-an-image/SKILL.md)
- [Reuse one piece in many places](skills/repurpose-content/SKILL.md)
- [Turn a trend into a post](skills/trend-to-post/SKILL.md)
- [Turn photos into an album](skills/photo-album-story/SKILL.md)
- [Write a newsletter issue](skills/newsletter-issue/SKILL.md)
- [Write a short video](skills/short-video-script/SKILL.md)
- [Write an article with sources](skills/fact-checked-article/SKILL.md)

### Creative

- [Brainstorm ideas](skills/brainstorm/SKILL.md)
- [Choose colours](skills/color-palette/SKILL.md)
- [Make a playlist](skills/playlist-maker/SKILL.md)
- [Pick a film](skills/movie-night-pick/SKILL.md)
- [Plan a podcast episode](skills/podcast-episode-plan/SKILL.md)
- [Plan a short video](skills/video-plan/SKILL.md)
- [Practice a presentation](skills/speech-practice/SKILL.md)
- [Take better photos](skills/photo-improve/SKILL.md)
- [Write a story together](skills/story-with-me/SKILL.md)

### Developer

- [Audit software support dates](skills/end-of-support-audit/SKILL.md)
- [Build a text pattern](skills/regex-helper/SKILL.md)
- [Build an API request](skills/write-api-request/SKILL.md)
- [Debug an error](skills/debug-an-error/SKILL.md)
- [Explain code](skills/explain-code/SKILL.md)
- [Fix risky dependencies](skills/fix-risky-dependencies/SKILL.md)
- [Look for real security problems](skills/security-check-a-repo/SKILL.md)
- [Make an app change by message](skills/ship-app-change-by-text/SKILL.md)
- [Review code](skills/code-review/SKILL.md)
- [Triage repositories each morning](skills/morning-repo-triage/SKILL.md)
- [Vet an MCP server](skills/vet-mcp-server/SKILL.md)
- [Write a database query](skills/sql-from-question/SKILL.md)
- [Write release notes](skills/release-notes/SKILL.md)
- [Write tests](skills/write-tests/SKILL.md)
- [Write up an incident](skills/incident-writeup/SKILL.md)

### Documents and files

- [Build a tracker](skills/build-a-tracker/SKILL.md)
- [Check my backups](skills/backup-check/SKILL.md)
- [Collect statements and bills](skills/download-my-statements/SKILL.md)
- [Compare two versions](skills/compare-documents/SKILL.md)
- [Fill in a form](skills/fill-in-a-form/SKILL.md)
- [Free up phone space](skills/phone-storage-full/SKILL.md)
- [Get ready to make a will](skills/write-a-will-prep/SKILL.md)
- [Make a file smaller](skills/file-too-big/SKILL.md)
- [Move to a new phone](skills/new-phone-setup/SKILL.md)
- [Organize files](skills/organize-files/SKILL.md)
- [Pull data into a table](skills/extract-table/SKILL.md)
- [Read a contract](skills/read-a-contract/SKILL.md)
- [Send a document to an e-reader](skills/pdf-to-ereader/SKILL.md)
- [Set up shared folders for a team](skills/tidy-company-files/SKILL.md)
- [Track expiry dates](skills/document-expiry-tracker/SKILL.md)
- [Write down how a job is done](skills/turn-process-into-guide/SKILL.md)

### Events and social

- [Find events to go to](skills/find-events-worth-going/SKILL.md)
- [Find something to do](skills/event-ideas/SKILL.md)
- [Find volunteering](skills/volunteer-match/SKILL.md)
- [Get back in touch](skills/reconnect-with-a-friend/SKILL.md)
- [Lead a book club](skills/book-club-guide/SKILL.md)
- [Meet people in a new place](skills/make-new-friends/SKILL.md)
- [Never forget an anniversary](skills/anniversary-planner/SKILL.md)
- [Organize a wedding](skills/wedding-tasks/SKILL.md)
- [Pick a game](skills/game-night/SKILL.md)
- [Plan a date](skills/plan-a-date/SKILL.md)
- [Plan a memorial](skills/plan-a-memorial/SKILL.md)
- [Plan a party](skills/plan-a-party/SKILL.md)
- [Remember people](skills/remember-people/SKILL.md)
- [Start a conversation](skills/conversation-starters/SKILL.md)

### Faith and culture

- [Celebrate a festival at home](skills/plan-a-festival-at-home/SKILL.md)
- [Plan around prayer or fasting](skills/prayer-and-fasting-times/SKILL.md)

### Family and care

- [Check in on an older relative](skills/elder-care-checkin/SKILL.md)
- [Choose the right pet](skills/choose-a-pet/SKILL.md)
- [Deal with school forms](skills/school-trip-and-forms/SKILL.md)
- [Digest school messages](skills/school-message-digest/SKILL.md)
- [Find a lost pet](skills/lost-pet/SKILL.md)
- [Find a name](skills/name-ideas/SKILL.md)
- [Hand over care](skills/caregiver-handover/SKILL.md)
- [Handle paperwork after a death](skills/after-a-death-admin/SKILL.md)
- [Help a parent with their phone](skills/help-an-older-parent-with-tech/SKILL.md)
- [Help with homework](skills/homework-helper/SKILL.md)
- [Keep a baby log](skills/baby-log/SKILL.md)
- [Keep a shared list](skills/shared-shopping-list/SKILL.md)
- [Plan the family week](skills/family-calendar/SKILL.md)
- [Prepare a babysitter sheet](skills/babysitter-sheet/SKILL.md)
- [Share chores with children](skills/chore-chart/SKILL.md)
- [Sign a child up for an activity](skills/activity-signup/SKILL.md)
- [Sort paperwork for a new baby](skills/new-baby-admin/SKILL.md)
- [Start a hard talk with a teenager](skills/talk-to-a-teenager/SKILL.md)
- [Write to a co-parent](skills/co-parenting-message/SKILL.md)

### Group chats

- [Organise a trip with friends](skills/group-trip-plan/SKILL.md)
- [Plan dinner in a group chat](skills/group-dinner-plan/SKILL.md)
- [Run a quick group vote](skills/group-poll/SKILL.md)
- [Settle group costs](skills/settle-up-group-costs/SKILL.md)

### Health and wellbeing

- [A short daily check-in](skills/daily-check-in/SKILL.md)
- [Book a new doctor or dentist](skills/new-patient-visit/SKILL.md)
- [Calm down now](skills/calm-down-now/SKILL.md)
- [Cut down or quit something](skills/quit-a-habit/SKILL.md)
- [Eat a bit better](skills/healthy-eating-start/SKILL.md)
- [Eat safely with an allergy](skills/eat-with-an-allergy/SKILL.md)
- [Find the cost before care](skills/compare-health-costs/SKILL.md)
- [First aid while help comes](skills/first-aid-basics/SKILL.md)
- [Follow through after a doctor visit](skills/doctor-follow-up/SKILL.md)
- [Keep a symptom diary](skills/symptom-diary/SKILL.md)
- [Make a workout plan](skills/workout-plan/SKILL.md)
- [Move more in the day](skills/walk-more/SKILL.md)
- [Prepare for a doctor visit](skills/doctor-visit-prep/SKILL.md)
- [Refill a prescription](skills/prescription-refill/SKILL.md)
- [Reflect with a journal prompt](skills/journal-prompt/SKILL.md)
- [Set up a medicine schedule](skills/medicine-schedule/SKILL.md)
- [Sleep better](skills/sleep-better/SKILL.md)
- [Sort medical bills and papers](skills/health-paperwork/SKILL.md)
- [Support a friend having a hard time](skills/support-a-friend/SKILL.md)
- [Take a desk stretch break](skills/stretch-at-desk/SKILL.md)
- [Train for a first run](skills/run-first-5k/SKILL.md)
- [Understand lab results](skills/lab-results-explained/SKILL.md)

### Home

- [Clear one room](skills/declutter-a-room/SKILL.md)
- [Cook with what is at home](skills/cook-with-what-i-have/SKILL.md)
- [Cut energy use](skills/energy-bill-cut/SKILL.md)
- [Deal with a neighbour problem](skills/sort-a-neighbour-problem/SKILL.md)
- [Find a plumber or locksmith now](skills/find-local-help-fast/SKILL.md)
- [Fix home internet](skills/fix-my-wifi/SKILL.md)
- [Fix something at home](skills/fix-it-guide/SKILL.md)
- [Get through a power cut](skills/power-cut-plan/SKILL.md)
- [Hire a tradesperson](skills/hire-a-contractor/SKILL.md)
- [Keep a home project moving](skills/manage-a-home-project/SKILL.md)
- [Keep plants alive](skills/plant-care/SKILL.md)
- [Keep up with home maintenance](skills/home-maintenance-calendar/SKILL.md)
- [Make a cleaning plan](skills/cleaning-plan/SKILL.md)
- [Make a home inventory](skills/home-inventory/SKILL.md)
- [Move house](skills/move-house/SKILL.md)
- [Order furniture and get it built](skills/furniture-and-assembly/SKILL.md)
- [Organize pet care](skills/pet-care-plan/SKILL.md)
- [Plan meals for the week](skills/meal-plan-week/SKILL.md)
- [Prepare a rental application](skills/rental-application-pack/SKILL.md)
- [Read a lease](skills/read-a-lease/SKILL.md)
- [Scale or adapt a recipe](skills/recipe-scaler/SKILL.md)
- [Search for a home to rent](skills/find-an-apartment/SKILL.md)
- [Set up a home routine](skills/smart-home-routine/SKILL.md)
- [Use up what is left](skills/use-up-leftovers/SKILL.md)
- [View a rental](skills/rental-viewing/SKILL.md)
- [What to do in the garden now](skills/garden-this-month/SKILL.md)

### Inbox and messages

- [Catch up on a group chat](skills/group-chat-catchup/SKILL.md)
- [Chase a reply politely](skills/follow-up-nudge/SKILL.md)
- [Clear a crowded inbox](skills/bulk-clean-inbox/SKILL.md)
- [Cut down newsletters](skills/unsubscribe-sweep/SKILL.md)
- [Draft a reply](skills/email-reply-draft/SKILL.md)
- [Find that message](skills/find-in-my-messages/SKILL.md)
- [Prepare a phone call](skills/phone-call-script/SKILL.md)
- [Reply with times you are free](skills/reply-with-free-times/SKILL.md)
- [Say something difficult](skills/hard-message/SKILL.md)
- [Send at the right moment](skills/send-later/SKILL.md)
- [Set an out-of-office message](skills/out-of-office-reply/SKILL.md)
- [Summarize a long thread](skills/thread-summary/SKILL.md)
- [Triage my inbox](skills/inbox-triage/SKILL.md)
- [Turn a voice note into text](skills/voice-note-to-text/SKILL.md)
- [Write a complaint that gets results](skills/complaint-letter/SKILL.md)
- [Write a real apology](skills/apology-that-works/SKILL.md)
- [Write email in the user's voice](skills/email-in-my-voice/SKILL.md)

### Information

- [Catch up on sports](skills/sports-catchup/SKILL.md)
- [Explain a new rule](skills/understand-a-new-law/SKILL.md)
- [Find a local service](skills/local-services-finder/SKILL.md)
- [Find voting information](skills/voting-info/SKILL.md)
- [Follow a topic](skills/follow-a-topic/SKILL.md)
- [Get a news digest](skills/news-digest/SKILL.md)
- [Turn weather into decisions](skills/weather-to-plans/SKILL.md)
- [Use a government service](skills/government-service-guide/SKILL.md)
- [Write to a representative](skills/civic-letter/SKILL.md)

### Learning

- [Cite sources](skills/cite-sources/SKILL.md)
- [Compare schools or courses](skills/research-a-school-or-course/SKILL.md)
- [Do a science project with a child](skills/kids-science-project/SKILL.md)
- [Explain it simply](skills/explain-simply/SKILL.md)
- [Get feedback on an essay](skills/essay-feedback/SKILL.md)
- [Get through exam week](skills/exam-week-plan/SKILL.md)
- [Learn a topic in seven days](skills/teach-me-a-topic-in-a-week/SKILL.md)
- [Learn from a wrong answer](skills/explain-my-mistake/SKILL.md)
- [Learn something new](skills/learn-a-skill/SKILL.md)
- [Make a study plan](skills/study-plan/SKILL.md)
- [Make flashcards](skills/flashcards-from-notes/SKILL.md)
- [Plan a college application](skills/college-application/SKILL.md)
- [Practise a language daily](skills/language-practice/SKILL.md)
- [Quiz me](skills/quiz-me/SKILL.md)
- [Read a scientific paper](skills/read-a-paper/SKILL.md)

### Money

- [Audit my subscriptions](skills/subscription-audit/SKILL.md)
- [Cancel a subscription](skills/cancel-a-subscription/SKILL.md)
- [Check a bill for mistakes](skills/check-my-bill/SKILL.md)
- [Claim travel expenses](skills/work-travel-expenses/SKILL.md)
- [Compare loan offers](skills/compare-loans/SKILL.md)
- [Dispute a card charge](skills/dispute-a-charge/SKILL.md)
- [Explain a payslip](skills/understand-my-payslip/SKILL.md)
- [File a claim](skills/insurance-claim-prep/SKILL.md)
- [Find and apply for aid](skills/apply-for-a-grant-or-aid/SKILL.md)
- [Gather tax papers](skills/tax-document-checklist/SKILL.md)
- [Get ready for tax season](skills/tax-season-start/SKILL.md)
- [Log payments to a spreadsheet](skills/log-payments-to-sheet/SKILL.md)
- [Lower a bill](skills/bill-negotiation/SKILL.md)
- [Make a monthly budget](skills/monthly-budget/SKILL.md)
- [Organize receipts](skills/receipt-organizer/SKILL.md)
- [Plan to pay off debt](skills/debt-payoff-plan/SKILL.md)
- [Prepare an expense report](skills/expense-report/SKILL.md)
- [Prepare to negotiate](skills/negotiate-anything/SKILL.md)
- [Review my insurance](skills/insurance-review/SKILL.md)
- [Review my spending](skills/spending-review/SKILL.md)
- [Save for a trip, wedding or home](skills/plan-a-big-goal-saving/SKILL.md)
- [Save for something](skills/savings-goal/SKILL.md)
- [Share home costs fairly](skills/split-household-costs/SKILL.md)
- [Shop for insurance](skills/insurance-quotes/SKILL.md)
- [Split costs fairly](skills/split-costs/SKILL.md)
- [Start an emergency fund](skills/emergency-fund-plan/SKILL.md)
- [Switch to a cheaper provider](skills/switch-provider/SKILL.md)
- [Talk about money with a partner](skills/money-talk-with-partner/SKILL.md)
- [Think before a big purchase](skills/big-purchase-check/SKILL.md)
- [Understand retirement saving](skills/retirement-basics/SKILL.md)
- [Work out a strange charge](skills/check-a-charge/SKILL.md)

### Research and decisions

- [Build a timeline](skills/timeline-builder/SKILL.md)
- [Check if something is true](skills/fact-check/SKILL.md)
- [Compare products](skills/compare-products/SKILL.md)
- [Find the right professional](skills/find-an-expert/SKILL.md)
- [Give a second opinion](skills/second-opinion/SKILL.md)
- [Honest pros and cons](skills/pros-and-cons-honest/SKILL.md)
- [Make a decision](skills/decision-helper/SKILL.md)
- [Questions for an expert](skills/expert-questions/SKILL.md)
- [Research a topic](skills/research-brief/SKILL.md)
- [Settle two different answers](skills/compare-ai-answers/SKILL.md)
- [Summarise a video or podcast](skills/summarize-long-video/SKILL.md)
- [Summarize something long](skills/summarize-article/SKILL.md)

### Routines and monitoring

- [Close the day](skills/end-of-day-wrap/SKILL.md)
- [Follow a set of companies](skills/company-watch/SKILL.md)
- [Know when to leave](skills/leave-on-time/SKILL.md)
- [Look after a flight day](skills/flight-day-watch/SKILL.md)
- [Never miss a bill](skills/bill-calendar/SKILL.md)
- [Send a morning briefing](skills/good-morning-brief/SKILL.md)
- [Set up a repeating task](skills/task-with-a-schedule/SKILL.md)
- [Set useful weather alerts](skills/weather-alert-rules/SKILL.md)
- [Track parcels](skills/track-my-deliveries/SKILL.md)
- [Track something by text](skills/track-a-habit-by-text/SKILL.md)
- [Watch a fare and rebook if it drops](skills/rebook-if-cheaper/SKILL.md)
- [Watch a page or price](skills/watch-for-a-change/SKILL.md)

### Safety and privacy

- [Act after paying a scammer](skills/money-sent-to-scammer/SKILL.md)
- [Act on identity theft](skills/identity-theft-response/SKILL.md)
- [Ask a company to delete data](skills/delete-my-data/SKILL.md)
- [Check a link before opening](skills/check-a-link/SKILL.md)
- [Check if something is a scam](skills/scam-check/SKILL.md)
- [Clean up passwords](skills/password-cleanup/SKILL.md)
- [Connect an account with least access](skills/connect-accounts-safely/SKILL.md)
- [Cut spam calls and texts](skills/stop-spam-calls/SKILL.md)
- [Do a privacy checkup](skills/privacy-checkup/SKILL.md)
- [Get back into an account](skills/password-reset-help/SKILL.md)
- [Handle a lost or stolen phone](skills/lost-phone/SKILL.md)
- [Lock down social accounts](skills/safer-social-media/SKILL.md)
- [Meet someone from online safely](skills/first-date-safety/SKILL.md)
- [Prepare for a local disaster](skills/wildfire-flood-plan/SKILL.md)
- [Prepare for emergencies](skills/emergency-kit/SKILL.md)
- [Recover a hacked account](skills/hacked-account/SKILL.md)
- [Remove an app's access](skills/disconnect-and-clean-up/SKILL.md)
- [Respond to a data breach notice](skills/data-breach-check/SKILL.md)
- [Set up a child's device](skills/child-online-safety/SKILL.md)
- [Stay safe when home is empty](skills/home-alone-safety/SKILL.md)

### Shopping

- [Be ready for a product drop](skills/catch-a-limited-release/SKILL.md)
- [Buy a product online](skills/buy-something-online/SKILL.md)
- [Buy second-hand safely](skills/second-hand-buy/SKILL.md)
- [Choose and send a gift](skills/gift-from-start-to-finish/SKILL.md)
- [Compare sizes and packs](skills/compare-unit-prices/SKILL.md)
- [Find a gift](skills/gift-ideas/SKILL.md)
- [Get money back after a price drop](skills/price-drop-refund/SKILL.md)
- [Judge product reviews](skills/spot-fake-reviews/SKILL.md)
- [Make a shopping list](skills/shopping-list/SKILL.md)
- [Order a meal](skills/order-food/SKILL.md)
- [Order the groceries](skills/order-groceries/SKILL.md)
- [Reorder something](skills/reorder-a-product/SKILL.md)
- [Return something](skills/return-an-item/SKILL.md)
- [Sell something used](skills/sell-something/SKILL.md)
- [Sell tickets you cannot use](skills/sell-tickets-i-cannot-use/SKILL.md)
- [Use a warranty](skills/warranty-check/SKILL.md)

### Small business

- [Answer a customer](skills/customer-reply/SKILL.md)
- [Build a staff rota](skills/staff-rota/SKILL.md)
- [Calm an upset customer](skills/handle-angry-customer/SKILL.md)
- [Chase an unpaid invoice](skills/chase-late-invoice/SKILL.md)
- [Check a new supplier](skills/check-a-supplier/SKILL.md)
- [Check a website](skills/website-check/SKILL.md)
- [Find public contracts](skills/find-tenders/SKILL.md)
- [Forecast cash](skills/cash-flow-forecast/SKILL.md)
- [Get ready for a client](skills/meeting-client-prep/SKILL.md)
- [Hire a first employee](skills/first-hire-checklist/SKILL.md)
- [Keep track of leads](skills/simple-crm/SKILL.md)
- [Manage ads inside firm limits](skills/run-ads-with-limits/SKILL.md)
- [Plan a month of posts](skills/social-content-calendar/SKILL.md)
- [Quote a freelance job](skills/freelance-quote/SKILL.md)
- [Reorder stock in time](skills/stock-reorder/SKILL.md)
- [Reply to an online review](skills/review-response/SKILL.md)
- [Run a launch day](skills/launch-day-run/SKILL.md)
- [Set a price](skills/price-a-product/SKILL.md)
- [Start the business week](skills/monday-business-brief/SKILL.md)
- [Take a new client from hello to booked](skills/client-intake/SKILL.md)
- [Win back old customers](skills/customer-win-back/SKILL.md)
- [Write a job ad](skills/job-ad-writer/SKILL.md)
- [Write a one-page business plan](skills/business-plan-one-page/SKILL.md)
- [Write a returns policy](skills/return-policy-writer/SKILL.md)
- [Write an invoice](skills/invoice-writer/SKILL.md)

### Tasks and planning

- [Ask for more time](skills/move-a-deadline/SKILL.md)
- [Break a project into steps](skills/break-down-a-project/SKILL.md)
- [Build a habit](skills/habit-builder/SKILL.md)
- [Decide what to do first](skills/prioritize-tasks/SKILL.md)
- [Decide what to drop](skills/decide-what-to-drop/SKILL.md)
- [Do a weekly review](skills/weekly-review/SKILL.md)
- [Do errands in one trip](skills/errands-in-one-trip/SKILL.md)
- [Do the monthly reset](skills/first-day-of-month/SKILL.md)
- [Empty my head](skills/capture-everything/SKILL.md)
- [Get unstuck](skills/stuck-on-a-task/SKILL.md)
- [Hand over a task well](skills/delegate-a-task/SKILL.md)
- [Plan my day](skills/plan-my-day/SKILL.md)
- [Track what others owe me](skills/waiting-for-list/SKILL.md)
- [Turn a goal into a plan](skills/goal-to-plan/SKILL.md)

### Travel

- [Check what I need to enter a country](skills/entry-requirements/SKILL.md)
- [Choose where to stay](skills/hotel-choice/SKILL.md)
- [Deal with lost luggage](skills/lost-luggage/SKILL.md)
- [Get by in a new place](skills/travel-day-abroad/SKILL.md)
- [Handle a delayed or cancelled flight](skills/flight-disruption/SKILL.md)
- [Keep a travel profile](skills/save-travel-profile/SKILL.md)
- [Keep travel papers together](skills/travel-documents-folder/SKILL.md)
- [Learn local customs](skills/local-etiquette/SKILL.md)
- [Make a packing list](skills/packing-list/SKILL.md)
- [Plan a day out](skills/day-trip-ideas/SKILL.md)
- [Plan a move to another country](skills/move-abroad-plan/SKILL.md)
- [Plan a road trip](skills/road-trip-plan/SKILL.md)
- [Plan a trip](skills/trip-planner/SKILL.md)
- [Plan a work trip](skills/business-trip/SKILL.md)
- [Prepare a visa application](skills/apply-for-a-visa/SKILL.md)
- [Prepare for trouble abroad](skills/travel-emergency-card/SKILL.md)
- [Reduce jet lag](skills/jet-lag-plan/SKILL.md)
- [Translate a photo](skills/translate-a-menu-or-sign/SKILL.md)
- [Travel with a pet](skills/pet-travel/SKILL.md)
- [Travel with access needs](skills/accessible-travel/SKILL.md)
- [Travel with children](skills/travel-with-kids/SKILL.md)
- [Use points well](skills/points-and-miles/SKILL.md)
- [When to leave for the airport](skills/airport-timing/SKILL.md)

### Vehicles

- [Appeal a parking or toll fine](skills/fight-a-parking-ticket/SKILL.md)
- [Buy a used car](skills/buy-a-used-car/SKILL.md)
- [Handle a breakdown or crash](skills/car-breakdown-help/SKILL.md)
- [Look after the car](skills/car-service-tracker/SKILL.md)
- [Plan charging](skills/ev-charging-plan/SKILL.md)
- [Sell a car](skills/sell-my-car/SKILL.md)

### Writing

- [Change the tone](skills/tone-changer/SKILL.md)
- [Make my writing clearer](skills/rewrite-clearer/SKILL.md)
- [Proofread](skills/proofread/SKILL.md)
- [Translate with context](skills/translate-with-care/SKILL.md)
- [Write a bio](skills/bio-writer/SKILL.md)
- [Write a condolence note](skills/condolence-note/SKILL.md)
- [Write a first draft](skills/first-draft/SKILL.md)
- [Write a reference letter](skills/reference-letter/SKILL.md)
- [Write a social post](skills/social-post/SKILL.md)
- [Write a speech or toast](skills/speech-or-toast/SKILL.md)
- [Write a thank-you note](skills/thank-you-note/SKILL.md)

## Contact

agent@connectorbay.com. Published by Unify Dynamics LLC. Independent of the assistants and services named in the skills.
