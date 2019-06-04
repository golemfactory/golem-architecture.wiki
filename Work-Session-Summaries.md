## 4.6.2019 - Arch workshop - 

- Review golem-client status - expected to have some working mock, so that a sample .NET Core client can be generated for the purposes of Market API demo.
- Continue with remaining bits of Activity API spec.

**Outcomes** 
- Reviewed the Market API mock REST/swagger.
- Discussed the term Agreements and Online Availability SLA ideas.

**Homework:**
- MB : Build https://github.com/golemfactory/golem-market 
     : requires sqlite static lib (check github repo of Rusqlite)
     : Generate and run C# client (use tests as included in golem_market_api)
       - Note the demo app also needs to generate sample offer and pass it to mock
- MB : Consider the term Agreements and Availability SLA ideas - prepare samples of relevant properties.

## 30.5.2019 - Arch workshop - Activity API spec cont

- Review the Activity API REST draft.
- Discuss possible strategies of communication of Golem NG to community and devs.
- Continue with remaining bits of Activity API spec.

**Outcomes:**
- The golem-client prototype (of Market/Activity API) which illustrates Demand/Offers, Market/Activity API scenarios plugged into Brass Golem Mainnet - should be a trigger of organized communication of "Architectural artifacts"
  - Shortly before the "reveal" of the poc, there should be a sequence of 'blogposts'??? prepping-up for the "reveal"
  - After the "reveal" of poc - publishing of BBxx artifacts should follow.

**Homework:**
- MB : update the Activity REST API draft with comments.
- MB : split the Work Session Summaries into Quarters.

## 28.5.2019 - Arch workshop - Activity API spec 

- Walkthrough the implementation and clarification questions re golem-client - Market REST API.
- Review TRANSFER command description and questions.
- Continue with remaining bits of Activity API spec.
- (added by PCh on behalf of @v and @reqc) Consider mid-term goals (till end of 2019) for Architecture
   - devcon workshop GU
   - golem-client
   - how to cooperate with other streams of work

**Outcomes:**
- Ad. golem-client prototype - to be delivered by 3rd June:
  - updated, stable swagger of Market REST API
  - a working mock-up of basic Market API scenario (ie. mock of Market API and set of sample, illustrative API requests)

**Homework:**
- MB: To come up with Activity REST API draft (for 'Control' segment) - including the ExeScript command JSON

## 23.5.2019 - Arch workshop - 

**Agenda:**
- Focus on transcoding scenario and talk-through the implementation aspects on Market API and Activity API.
  - Consider esp. the TRANSFER operation
- Discuss TRANSFER operation in context of all ExeUnit types.
- refresh contents and fill descriptions in architecture column https://trello.com/b/N8peqJmJ/mid-term-goals-copy



**Outcomes:**
- Created PoC sample Demand/Offer for the golem-client scenario 
  - MB to adjust the transcoding.md sample scenario and upload to repo
- Discussed the ActivityAPI concepts
- Considered the implementation of TRANSFER operation (in generic context)
  - MB to prepare sequence diagrams for TRANSFER based on examples created during session.


## 21.5.2019 - Arch workshop - Activity API - TRANSFER

**Agenda:**
- (done offline) Consider impact of golem-client MarketAPI facade on Golem Brass and golemapp.py.

**Outcomes:**
- Ad. sample use case selection:
  - Restated objectives/conditions of golem-client:
    - To demonstrate full scenario (Market API, Activity API, Payment API)
    - Must not extend Brass Provider
      - Use-case limited to batch processing
    - Must not be Blender...
  - *Transcoding seems the best scenario* 
  - Other cases considered:
    - Dask - this would best work in interactive service model
    - Golem Continuous Integration - would imply security issues (as requires privileges to run docker within docker...)
    - GROMACS - requires clustered providers 
    - Machine Learning (eg. TensorFlow)

## 14.5.2019 - Arch workshop - 

**Agenda:**
- Discuss further task breakdown of golem-client work (+Ola & Paula)
- Consider short- and long-term responses to Reddit: https://www.reddit.com/r/GolemProject/comments/bn3q9b/question_for_team  
- Review updates for input and content for discussion on Graphene reqs with ITL

**Outcomes:**
- On providing "resources" for the golem-client prototype - possible models:
  a. Assign various team-members on part-time, but indefinitely (suitable for undefined, research tasks)
  b. Assign various team members on full-time, for individual tasks (optimal for well-defined tasks)

  1. (PJ+AS): To give heads-up of the golem-client initiative and intent to provide staffing assembled from existing teams, on best-effort basis (communicate on 22.05.)
  2. (MB): (After the announcement mentioned in 1.) To turn to individual teams with a "Request" for x-amount of people resources of specific profiles, either full-time or part-time

**Homework:**
- MB: Sendout the ITL invite for review

## 10.5.2019 - Arch workshop - Prepare for ITL discussion

**Agenda:** 
- Review all input and content for discussion on Graphene requirements to ITL
- Need to agree the approach to containered app 'standard layout' - do we include Clay team in this (as it already is on simple task api wbs), or do we do it ourselves separately? 

**Outcomes**
Notes ad ActivityAPI:
- (done) DESTROY should actually be a DestroyActivity() operation. 
- (done) All others can be in ExeScript (and thus will remain confidential in Activity API scenario)
- (done) Refine the generic sequence diagram to reflect the discussions
- (done) Refine the SGX sequence diagram to reflect the discussions (and example table in doc)
  - Use colour coding to indicate encrypted vs nonencrypted messages are sent in SGX sequence diagram
- (done) Refine the example table in doc (how commands are implemented in ExeUnit samples)

Some more fundamental reqs/assumptions on SGX-enabled ExeUnit:
1) We expect that the ExeUnit must be capable of providing confidential communication between Requestor and Provider 

**Homework:**
- MB: (done) Integrate the comments into docs (Activity API and SGX exeunit)
- MB: (done) Prepare a draft of "Invite" to be sent to ITL and share for review.

## 2.5.2019 - Arch workshop - SGX ExeUnit workshop

**Agenda:** 
- Prep-work for workshop with ITL
- Need to have a rough understanding what an "SGX ExeUnit" should be capable of. Possibly expressed via ExeScript commands it supports - ITL should respond on how these commands are implemented.

**Outcomes:**
- We need to design a sequence diagram illustrating the ActivityAPI scenarios to serve as illustration for defining SQL/Graphene requirements. 
- As founding assumptions we agree:
  - The control over Activity execution in exeunit shall be conducted using ExeScript statements, generated by App and sent to GolemDaemon.
  - For SGX scenario the GolemDaemon shall include logic which is SGX-aware (ExeUnit Proxy???) responsible for handling the key-exchange with enclave, and secure ExeScript forwarding (which may include some part of implementation of eg. TRANSFER operation)
    - The above is important as it allows for proper control over the "into-from enclave" secure pipeline.
- Also for the generic ExeScript execution model:
  - Need to design how the results are returned from ExeScript commands
  - The result from ExeScript command consists of status code (OK/ERROR CODE) and free data (may be ExeUnit-type specific, eg. may include SGX-specific metadata, public key, etc.)
  - Batches of ExeScript commands return collections of Results of subsequent commands in batch.

**Homework:**
- MB: (done) To integrate above comments into the ActivityAPI specs doc
- MB: (done) To draw generic ActivityAPI illustrating the basic flow of ExeScript (DEPLOY/START/TRANSFER/DESTROY)
- MB: To design a sequence diagram illustrating the components/modules in SGX-enabled ExeUnit, to indicate the key operations and highlight how they would work in SGX/Graphene context -> this shall become input/pre-req for discussion with ITL On Graphene requirements
- MB: Prepare a draft of "Invite" to be sent to ITL and share for review.
- MB: (done) Run the current GolemCLI reimplementation (need to switch to gcc build toolset?)
 

## 25.4.2019 - Arch workshop - Graphene requirements

**Agenda:** 
1) Define scope of workshop with ITL (with some prerequisites) so that as a result - a more specific set of Graphene requirements can be agreed. Prerequisites to be considered:
    - Set the objective as "run arbitrary binary directly in SGX enclave"
    - Probably expect some binary package format (so layout needs to be defined)
    - Which platforms/ SGX versions/ OSes are feasible? 
    - Batch vs interactive service execution - how each of these could look in enclave with Graphene?
      - Attestation of enclave itself? Verification of outputs returned from enclave? Non-repudiation (esp. with external arbitrage)?
      - Protected files?
      - Network access?
    - ...

**Outcomes:**

1) Can Golem receive access to any existing concept documentation for:
- Existing Graphene Roadmap, including:
  - Protected files - the files are here: (https://github.com/golemfactory/golem-sgx/wiki)
  - Secure Network - no concrete roadmap, there is an Intel-provided API for secure network operations (LG to digout the slidedeck???)

2) It must be easy to deploy "things" in enclave
  - A non-developer should be able to run his application in enclave (no additional steps, tools, manifests...)

3) Graphene launch is very slow currently
  - The launch of binary in enclave should be quick (how quick???)

4) The problem of "forking"
  - As to run an executable, one needs to provide a manifest, if this executable want to spawn another executable - it would need to provide the manifest for that other executable. 
  - In theory it should be possible to apply the "root manifest" to whole process hierarchy...
  - The problem of "shared memory"  

5) Platform
  a) Graphene is able to execute Linux executables in SGX enclaves
  b) It is a target for Graphene to be able to run Linux executables with WIndows as a host OS
  c) Graphene does not intend to enable running other OS' binaries... (ie. there is room for other projects)

**Homework:**

MB: Prepare a draft of "Invite" to be sent to ITL and share for review.

## 23.4.2019 - Arch workshop - GolemCLI rebuild exec planning

**Agenda:** 
1) Define initial execution plan for GolemCLI reimplementation:
 - Owner, squad
 - iterations scoping, etc.
2) Refine Golem reqs for Graphene (see below, outcomes from 17.4.)

**Outcomes:**
- General comment on Golem Factory staff structure: would a "matrix structure" be more adequate to represent the org structure via the "skill pools" (Rust devs, Python devs, QA engineers, Analysts, Researchers) vs "work streams" (Brass support, Clay dev, GU dev, etc.)?
 
- rust golemcli WBS created with draft plan for Phase 1 (https://docs.google.com/spreadsheets/d/1RGGj8ArXySmYVywczyXRAqiUrUlCA9VuhA81zGSUmiA/edit#gid=0)
- MB to liaise with ŁG to convince to delegate R&D team representative(s) to rust-golemcli
- PJ to sanction the rust-golemcli initiative kickoff with resources suggested in WBS


- Golem reqs re. Graphene:
  - Prepare scope of "requirement setting" session with ITL:
    - Set the objective as "run arbitrary binary directly in SGX enclave"
    - Probably expect some binary package format (so layout needs to be defined)
    - Which platforms/ SGX versions/ OSes are feasible? 
    - Batch vs interactive service execution - how each of these could look in enclave with Graphene?
      - Attestation of enclave itself? Verification of outputs returned from enclave? Non-repudiation (esp. with external arbitrage)?
      - Protected files?
      - Network access?
    - ...


## 17.4.2019 - Arch workshop - GolemCLI rebuild concept sharing (2)

**Agenda:** 
- Sharing of golemcli roadmap ([link](https://docs.google.com/document/d/1h1pUB-LT6YwozfqX9rAO7vrgzM5CaGGr9WsePeZ95C8/edit#)) with Ola

**Outcomes:**
- Question: should Simple/Basic Task API be progressed at all?
  - The answer is: yes, this needs to be progressed, however the approach to "soft launch" needs to be deferred until strategic decisions on Golem's communication are made (June 2019).
  - It would be helpful to work on Simple Task API having in mind it's compatibility with Activity APIs ExeScript (so that the Simple Task API integrations can still be plugged under generic Activity API model)

- Question: Should the rust-golemcli be progressed and how?
  - Yes, now requires execution plan, resourcing, methodology. Can/Should be started in parallel to Simple/Basic Task API.
    Requires reiteration of GolemCLI scope and task defs.

- DevCon input proposal:
  - Demo of GU integration and setup (...also involving the WASM execution env.?, rust-golemcli?)
  - WASM-related workshop

- Golem requirements from Graphene (kickoff)
  - First goal: run a "host direct" binary in Graphene-based ExeUnit (so that it is executed in SGX enclave) 
  - Ultimate goal: run "normal" Docker container in SGX enclave:
    - Issues today: Graphene uses glibc from x years ago, so it is impossible to launch "modern" images on graphene.
    - It is difficult to upgrade grpahene to recent glibc, because of changes introduced in glibc

## 12.4.2019 - Arch workshop - GolemCLI rebuild concept sharing

**Agenda:** 
- Sharing of golemcli roadmap ([link](https://docs.google.com/document/d/1h1pUB-LT6YwozfqX9rAO7vrgzM5CaGGr9WsePeZ95C8/edit#))

**Outcomes:**
- Question: should Simple/Basic Task API be progressed at all?
  - It makes sense to develop this **changing assumptions** to:
    - Do not publish the Simple Task API openly but instead invite trusted integrators to have a play and then announce 3rd party integrators, and
    - ...work on Simple Task API having in mind it's compatibility with Activity APIs ExeScript (so that the Simple Task API integrations can still be plugged under generic Activity API model)
    - Simple Task API can be published but only when we already have a stable plan to release the generic Activity API (and relevant SDK)

- DevCon input proposal:
  - Demo of GU integration and setup...
  - ...also involving the rust-golemcli


## 9.4.2019 - Arch workshop - Activity API Alignment

**Agenda:**
- Review Marek's notes on Simple Task API to get better understanding of it's scope - so that we can come up with better alignment.

**Outcomes:**
- We have generated 4 topics which would be relevant for Golem's future:
1. Market API - Distributed Market Protocol implementation
2. Golem-net with following requirements:
   - Improve UX (1-port, muxing, relays...)
   - Fame points (for using and contributing to libp2p)
3. Implementation of subsequent GU integrations/artifacts
   - Gumpi
   - Gromax
4. Rewrite GolemCLI in Rust and make it a platform for implementing facades for *APIs
   - Market API
   - others

## 4.4.2019 - Arch workshop - Activity API Alignment

**Agenda:**
- Invite Marek F. for alignment of first Activity API segment draft.

## 2.4.2019 - Arch workshop - Activity API Kick-off

**Agenda:**
- Review artifacts created.
- Review first Activity API segment draft. 

**Outcomes:**
- Concept of ExeScript - a simple sequential language to be executed on Provider Node on Requestor's request
  - The ExeScript operations correspond to ExeUnit interface
    - The definition/specification of an ExeUnit must include indication of how ExeScript commands are executed (what do they mean in context of the ExeUnit) 
  - ExeScript commands:
    - DEPLOY
    - DESTROY
    - START
    - EXEC ???
    - STOP
    - PAUSE
    - RESUME
    - TRANSFER
      - transfer is used to transfer data to/from Provider node (effectively ExeUnit)

**Homework:**
- MB Compile the notes and prepare for catch-up with MF on Thursday

## 29.3.2019 - Arch workshop

**Agenda:**
- Align the "Task API" vs "Activity API scope" with PR and MF.

**Outcomes**
- We have reviewed the scopes of "Activity API" and its capability levels/segments:
  - Control (start, abort, suspend, resume)
  - Transport ("input", "output", streaming)
  - State (GetState, GetUsage)
  - Events (...ability to define, publish and subscribe to events raised by app hosted Provider...)
  - Persist (dump, restore)
- We have identified a concept of "ExeUnit" - a component instantiated by the Golem Provider daemon to run Activities on. The ExeUnit "hosts" the payload application, so that it runnable and controllable within Golem ecosystem. The ExeUnit needs an interface specification, and there needs to be correspondence between the Activity API segments and the ExeUnit interface segments.
- Marek with Clay team have begun work on "Simple Task API" which specifies the interaction between the application hosted by a Golem daemon and the ExeUnit it is hosted in. 
- We propose to progress work on Activity API, by following sequence:
  - pick a capability segment, draft its scope and operations.
  - define corresponding operations in ExeUnit interface.
  - review impact of ExeUnit interface on the "Task API" concepts - and align/resolve discrepancies.

Actions:
1) Establish the BB05 Golem Activity Protocol building block document.
  - Record the Activity API Capability segments.
2) Review and agree the Activity state diagram.
3) Pick the first capability segment and propose draft API operations as well as ExeUnit operations.
4) Invite Marek F. to "even" Arch workshops for alignment



## 26.3.2019 - Arch workshop

**Agenda:**
- Share and review the current state of Golem Standards stub - agree next steps.
- Backlog review 

## 22.3.2019 - Arch workshop

**Agenda:**
- Graphene ng vision sharing 

## 19.3.2019 - Arch workshop - Cancelled on MB request

## 15.3.2019 - Arch workshop 

**Agenda:** 
- Return to Provider Metamodel and review the activity flow in Provider implementation (relate to the Market API DIstributed Protocol specs content)
   - Need to start outlining Activity API and Payment API.
- Status update ad Market API Distributed Protocol Implementation specs

Homework:
- PR to do feasibility study of Market API to Brass Golem tunneling (poc implementation of Market API on top of Brass Golem protocol) 

## 12.3.2019 - Arch workshop 

**Agenda:** 
- Review of Baltic LSC workshop
- Update to R&D team on the progress on Golem Computing Resource Standards

Homework:
- MB: Adjust the D&O Language Specs to latest syntax (props and samples). Also replace all .time.sec with duration_sec.
- MB: Invent and unify the definition of usage vector property (golem.svc.usagevector vs golem.usage.vector???)
- MB: Refactor the Provider model diagram to reflect the revised discussed design

## 8.3.2019 - Arch workshop 

**Agenda:** 
- Review Golem Standards breakdown structure - check homework, propose assignment of standard definition work to people?
  - Expected product: proposed task plan of distributing work on Standards.

- [by P.Chr] naming clash: Marketplace vs Market API
   > it appears (at least to MP) that names: Marketplace (R&D is working on) and Market API (our work) can be confusing in communication. Do we need to rename one of them or just describe carefully?


## 7.3.2019 - Arch catch-up - Enclave computing master vision
We have covered diverse TEE (mostly SGX) subjects and possible use-cases:
- SGX in gaming dev (supporting parts of game servers in TEE)
  - bridge between game dev and BC
  - server logic balancing (part of this logic can be hosted on clinets' machines)
  - fully decentralized game servers
- DRM
- atomic swap
- DEX
- license enforcing/checking via SGX (e.g., local trusted license servers)
- docker under Win via graphene
- decentralized services
  - e.g., streaming service (client may also be required to have some sort of TEE enabled)
  - e.g., already mentioned game servers
  - e.g., computational chemistry service (data confidentiality as one of the most important concerns)

We also considered what to do next within Golem Unlimited
- WASM: this fruit is hanging much lower, but it seems less desirable from user perspective
- SGX: technology is not yet mature and usable, but it could attract more users

### EDIT (from @v)
- distributed compilation in TEE (studios do it all the time, utilizing resources from data centers; looks like a good fit for Unlimited)
- cooking in TEE
- parts of pipelines in TEE

## 5.3.2019 - Arch workshop 

**Agenda:** 
- Review Golem Standards breakdown structure - check homework, added new standard areas & concepts (eg. caps, net, examples)

## 1.3.2019 - Arch workshop 

**Agenda:** 
- Define Golem Standards breakdown structure - define areas and hierarchy so that work on standards can be scaled across the team.

- Return to Provider Metamodel and review the activity flow in Provider implementation
- Status update ad Market API Distributed Protocol Implementation specs
- [by P.Chr] naming clash: Marketplace vs Market API
   > it appears (at least to MP) that names: Marketplace (R&D is working on) and Market API (our work) can be confusing in communication. Do we need to rename one of them or just describe carefully?
- Decide the next steps in "Golem licenses" thread?
  - it seems there needs to be a decision of principle as to what level of legal compliance is expected. 


## 27.2.2019 - Arch workshop - Recap open threads.

**Agenda:** 
- Recap the Golem Standard stub structure

**Outcomes**
- (Licenses) R&D squad needs to regroup and reconsider the licensing model. When ready - the adjusted vision shall be raised to "Arch workshop" forum with intent of placing license-related interactions within the *API context. Signal from R&D is expected when they are ready to return to the subject.

## 15.2.2019 - Arch Workshop - Licensing model chat

**Agenda:** 
- Licensing model chat - first review of comments to document

**Outcomes**
- Licensing is a complex and multidimensional problem and requires further decomposition to isolate scenarios/cases to focus on.
- One of scenario categories is license service implemented on blockchain - this looks like a separate (interesting) project where coupling with mainstream Golem implementation seems marginal (ie. Golem Apps may want to use such service, but it is not a dependency for Golem implementation, nor existing APIs)
  - It would be worthwhile to include (in the license article) a study of existing blockchain-base software licensing solutions.
- A question of App Manifest and its mandatory status: 
  - The main benefit of such manifest is a binding of software package to licensing model & information.
  - A separate App Manifest seems redundant, as:
    - A Golem App (specific "integration": use case implementation UI) needs to be downloaded to Requestor node - and it includes logic to formulate Demands
    - Demands include app description properties and relevant licensing properties (ie. the binding of license is implied by the Golem App itself)
    - According to licensing properties the Provider side (ie. it's execution environment) should be able to validate the license (ie. calculate thumbprint of relevant payload to validate against License Service, etc.) - but the specifics of this activity are still very vague
  - An App Store (as a catalogue of App Manifests) seems useful, but again - not really coupled with Golem Network itself. Ie. Golem Ecosystem does not require App Store to function properly.

- Casual question - has MS Windows license conditions been validated - ie. do they allow "selling" computing power in a network such as Golem?

**Homework**
- ?? Need to specify the sequence of Simple Golem License usage scenario (the simplest case) - to identify any interactions/impact on Market API/Activity API.
  - Eg. Is Simple Golem License resolution a case for property aspects maybe???
- LG/WN: Liaise with Hoard team to exchange thoughts on TaaL concept.
- It seems we need a follow-up. This time with objectives:
  - Narrow-down the scope of focus.
  - Formulate next steps


## 14.2.2019 - Arch Catch-up

**Agenda:** 
- Discuss the multi-activity scenario of "dynamic sub tasks in video transcoding" in the context of Market API (raised by Radek)

## 12.2.2019 - Arch Workshop - Provider Metamodel review

**Agenda:** 
- Review of standard artifact stubs in [repo](https://github.com/golemfactory/golem-architecture/tree/draft/standards)
  - Re "Standardization Framework" - What are sensible dimensions which should be standardized?
- Return to Provider Metamodel and review the activity flow in Provider implementation
- Status update ad Implementation specs

**Homework:**
- PCh: Adjust standard stubs to layout agreed on meeting.
- MB: Adjust Resolver poc to filter criteria format (types in constraints)

## 5.2.2019 - Arch Roadmap Communication Briefing

**Agenda:** 
- Meet MP to introduce to Golem Arch Roadmap
  - Run through the Arch Method slidedeck
  - Show current Building Blocks and their artifacts
  - Show the subsequent actions spreadsheet and discuss Trello

**Homework:**
- MP: Explore the architectural document repository starting from "D&O Matching - Problem Statement". Provide feedback on what content seems potentially useful for external communication of Golem Arch proceedings.

## 1.2.2019 - Arch Workshop - Provider Metamodel review

**Agenda:** 
- Consider content that could be used for external publication - Invited MP for a walkthrough session on Tuesday
- Started standards documentation stub in golem-architecture repository (drafts branch)

**Homework:**
- PCh: Walkthrough https://docs.google.com/document/d/1tzMrhdBr9wiUXtSn1JO18MmIiP31dkMakdjStnF3eZY/edit# and move the property samples into relevant property categories in https://github.com/golemfactory/golem-architecture/tree/draft/standards

**Backlog:**
- Homework:
  - All: Re "Standardization Framework" - What are sensible dimensions which should be standardized?


## 29.1.2019 - Arch Workshop - Market API finishing

**Agenda:** 
- Status update ad Implementation specs
- Apply updates to D&O Specification Language
- High-level walk through the remaining APIs/modules and sketch their interfaces, for the purpose of drawing a high-level end-2-end control flow through Golem software.

**Homework:**
- MB: Prepare summary of topics to be covered and propose sequence & approach.

**Backlog:**
- Homework:
  - All: Re "Standardization Framework" - What are sensible dimensions which should be standardized?

## 25.1.2019 - Arch Workshop - Market API review, cont.

**Agenda:** 
- Stamp the Market API description as (stable) 
- Build a compelling Brass Blender (PR to extract sensible property examples for a valid description)
- Discuss implementation of aspects
- Status update ad Implementation specs
- High-level walk through the remaining APIs/modules and sketch their interfaces, for the purpose of drawing a high-level end-2-end control flow through Golem software.

**Backlog:**
- Homework:
  - All: Re "Standardization Framework" - What are sensible dimensions which should be standardized?

**Output**
- MB: Send invite for Tuesday to: team leads.
- PR&MB hone the input to Brass Blender example.

## 23.1.2019 - Arch Workshop - Market API review, cont.

**Agenda:** 
- Stamp the Market API description as (stable) 
- Discuss implementation of aspects
- Status update ad Implementation specs
- High-level walk through the remaining APIs/modules and sketch their interfaces, for the purpose of drawing a high-level end-2-end control flow through Golem software.

**Backlog:**
- Homework:
  - All: Re "Standardization Framework" - What are sensible dimensions which should be standardized?

**Output**
- Do we still need another "Wait" to listen for TerminateAgreement events, or does this belong to Activity API?
- Is TerminateAgreement a common operation?

## 18.1.2019 - Arch Workshop - Market API review, cont.

**Agenda:** 
- Stamp the Market API description as (stable) --- yeah, you wish... :P

**Output**
- Do we still need another "Wait" to listen for TerminateAgreement events, or does this belong to Activity API?
- Is TerminateAgreement a common operation?

## 15.1.2019 - Arch Workshop - Market API review, cont.

**Agenda:** 
- Discuss with R&D (Lukasz Glen) the topics they had raised.
- Reiterate the shape of Market API, verify methods, parameters and results (as per Golem API Spec Section 5.2.2. and Market API Swagger specs in [https://github.com/golemfactory/golem-model/tree/master/market/spec](https://github.com/golemfactory/golem-model/tree/master/market/spec))

**Backlog:**
- High-level walk through the remaining APIs/modules and sketch their interfaces, for the purpose of drawing a high-level end-2-end control flow through Golem software.
- Homework:
  - All: Re "Standardization Framework" - What are sensible dimensions which should be standardized?

## 4.1.2019 - Arch Workshop - Market API review, cont. (Cancelled)

Time used for general catch-up on Golem situation and technical chat on low-level aspects of Market API.

**Homework (for the week):**
- (MB) Fill the gaps in Market API documentation (eg. remaining implementation options, put descriptions in to have it over with, etc.)
- (MB) Read and understand the "[Anti-sybill Model 0](https://github.com/golemfactory/golem-model/blob/master/market/doc/Model0.pdf)"
- (MB) Continue on Demand&Offer Resolver prototype
- (PR&PCh&AS?) Build draft specs of Market API Dedicated Protocol specs (GitHub markdown file in [https://github.com/golemfactory/golem-model/tree/master/market/spec](https://github.com/golemfactory/golem-model/tree/master/market/spec)?):
   - Overview of Requestor & Provider side's implementation elements
   - Description of how subscription works on each side (free-form diagram? UML communication diagram? UML sequence diagram?)
   - Draft layout of messages used in the protocol
   - For each of Market API methods - behaviour summary and/or pseudocode
   


## 28.12.2018 - Arch Workshop - Market API review, cont.

**Agenda:** 
- Follow-up of Market API review, discussion on method signatures and semantics:
  - Collect() - questions about objects returned by collect() call - are we ok with collect() returning both Demands/Offers and Dynamic Property resolution calls?
  - Post() - if Post() is to be used for Demand/Offer negotiation, should it include the "accept"/"reject" flag?

**Homework:**
- (MB) Rewrite the Market API functions into "functions" (see comments in API doc) and integrate comments.
   - eg. collect() on Requestor side must return both 'public' and 'private' Offers
- (MB) Need to restore the find/scan() function (on both sides) - what would be the parameter of such function??? 
Offer/Demand?
- (All) For consideration:
   - Alt-Golem compatibility - can Alt-Golem be implemented on MarketAPI, assuming that:
    - Alt-Golem matching mechanism is based on a Market server (trusted)
    - Alt-Golem is Data centre focused
    - Alt-Golem handles "bulk offers"
   - Unlimited
    - Can Unlimited handle "bulk offers"?
   - Do we want to distinguish "Suspended" agreement state???


**Backlog:**
- High-level walk through the remaining APIs/modules and sketch their interfaces, for the purpose of drawing a high-level end-2-end control flow through Golem software.
- Homework:
  - All: Re "Standardization Framework" - What are sensible dimensions which should be standardized?

## 21.12.2018 - Arch Workshop - Market API review

**Agenda:** 
- Reiteration of the interfaces of Market API and logic behind the methods. Market API defined as split in two sides, Requestor and Provider, each with following methods:
  - Subscribe()
  - Collect()
  - Post()

## 18.12.2018 - Golem Demand&Offer Matching - Follow-up 6

**Agenda:** 
- Review & reiterate the Market API operations? Is it sufficient, generic enough?
   - Use Przemek's example first (where the requested service parameters change between "discovery" and "contract signing")
- Review homework:
  - All: Do we allow Offers without pricing function (for "open" Offers)?

Homework:
- MB: integrate comments in the Language and Matching documents
- MB: send out the links to Contract API/Agreement handshake


## 14.12.2018 - Golem Demand&Offer Matching - Follow-up 5

**Agenda:** 
- Adjust timing for regular catch-ups
- Review diagram from JR?

Homework:
- MB: reach out to dev team for support in designing specs for Market API Implementation (done)
- MB: Integrate all pending comments in docs
- MB: Provide comments to the JR's high-level diagram 

## 13.12.2018 - Arch catch-up

**Notes:** 
- Updated "Demand&Offer Specification Language" to add parametric/dynamic property syntax.

**Agenda:** 
- Review the proposed Demand&Offer syntax changes
- Adjust timing for regular catch-ups


## 11.12.2018 - Golem Demand&Offer Matching - Follow-up 4

**Participants:** PJ, PR, PCh, MBenke, MB

**Agenda:** 
- Discuss options for more frequent interaction (daily catch-ups?)
- Review Hybrid Implementation
   - Including the 2 scenarios description given as homework
- Review draft Matching Use Case scenarios to cover.

** Notes **
- For R&D squad for consideration - should we also consider a scenario of realistic interactive (presumably: pay-as-you-go) service? Progressive rendering? Transcoding?
- 

** Homework **
- All: Do we allow Offers without pricing function (for "open" Offers)?
- All: Re "Standardization Framework" - What are sensible dimensions which should be standardized?
- PR*PCh: Update the Hybrid Implementation description with specs for network nodes' responsibilities, including the mechanism for fetching "dynamic" properties.
- MB: Think and porpose alternative syntax for prametrized properties.
- MB: Send invites for daily catchups (12-13)



## 7.12.2018 - Golem Demand&Offer Matching - Follow-up 3

**Participants:** PJ, PR, PCh, MB

**Agenda:** 
- Walk through the proposed Service Standardization rules.
- Walk through the amendments to Demand&Offer Specs Language changes (Strong/Weak Matching, Strength Metrics)
- Start building draft Matching Use Case scenarios to cover.
- Walk through the Hybrid Implementation concept ideas.

**Homework:** 
- MB: Rewrite the Golem Brass Task protocol into the Matching doc.
- MB: Elaborate on Service Standards structures (examples needed for both hierarchical and multidimensional) - Question: how can we define the decomposition rules for categories/dimension? In other words: what approach do we take to define the standard?
- MB: Elaborate more on anti-spam requirements in Market API as well as Contract API (to prevent spamming there must be some cost incurred on sending party)
- PR/PCh: Please elaborate on implementation of two scenarios in Hybrid Matching mechanism?
- MB: Propose options for more frequent iterations/catch-ups.

## 4.12.2018 - Golem Demand&Offer Matching - Follow-up 2

**Participants:** PJ, PR, PCh, MB

**Agenda:** 
- Review the restructuring of Demand&Offer Matching Problem Statement section.
- Review the conclusions re. generic graph model (explain how classic "matching in graph" may not be directly applicable here)
- Discuss who can provide appropriate Golem Brass approach description for the doc?
- Address PJs request to reiterate the generic scenarios (without going into specific implementations)

**Homework:** 
- MB: Write down description of the "Luxury Broker" scenario in the Use Cases section.
- PJ: Review the "Problem Statement" section, add comments.
- PR: Review the input on "Hybrid Implementation", add comments.

## 28.11.2018 - Golem Demand&Offer Matching - Follow-up

**Participants:** PJ, PR, PCh, MB

**Summary:** Discussed three main bidding models, "Tender model" suggested as most popular and practical. Homework assigned:

MB: 
1. Update "Demand&Offer Matching" with notes of discussed points.
2. Update "Demand&Offer Specification Language" with a concept of Match Strength metric, which could be used in some implementations of matching algorithm for optimizations.
3. Update "Market API" specification with Demand/Offer Remove & Unsubscribe operations.
4. Reach out for R&D to ask for collaboration from Marcin Benke.

PR & PCh:
1. Work on a concept of "hybrid" implementation of matching algorithm, place relevant notes in "Demand&Offer Matching" document.

## 27.11.2018 - Golem Demand&Offer Matching - Kick-off

**Participants:** PJ, PR, PCh, MB

**Summary:** Kick-off of Problem Statement discussion, results here: [https://docs.google.com/document/d/1yTupuRsN9DKVrK1TPhM6dBxKCAPk0wCB8KxRf57ZkV4/edit?usp=sharing](https://docs.google.com/document/d/1yTupuRsN9DKVrK1TPhM6dBxKCAPk0wCB8KxRf57ZkV4/edit?usp=sharing)

## 15.11.2018 - Requestor metamodel - Review

**Participants:** MF, AW

**Summary:** TBC


## 26.10.2018 - Demand & Offer - Pricing, cont.

**Participants:** JR, MF, AW

**Summary:** Review of pricing function ideas. Summary provided here: https://github.com/golemfactory/golem-architecture/wiki/Pricing-specifications

## 25.10.2018 - Execution Environments

**Participants:** JR, MF, PR, MK (ITL)

**Summary:** Initial review of the definition of Execution Environments ("hosting" Plugins) for Golem. Summry of notes is here: https://github.com/golemfactory/golem-architecture/wiki/Execution-environments 

## 25.10.2018 - Demand & Offer - Pricing

**Participants:** JZ, JR, MF, AW, MB

**Summary:** Spontaneous catch-up/review chat with Julian. Recap of proposed pricing function model and price estimation request mechanism - idea of DSL dedicated to Golem Service Pricing considered. 

## 25.10.2018 - Market & Market actions

Brainstorm of possible Demand&Offer matching implementations.

**Participants:** PJ (absent), JR, MB

**Summary:** Postponed

## 25.10.2018 - Provider metamodel - Review

**Participants:** MF, AW, MB

Review session of the Provider metamodel.

**Summary:** Updates to  https://docs.google.com/document/d/19MtGP6mQrS8BzOfE2jqVHSBPwYJtd96OvOw5PxuG61M/edit#heading=h.bdg90ydyrsrs **Section 3.2.**

## 24.10.2018 - Demand & Offer - Properties lifecycle

**Participants:** PJ (absent), JR, MB

**Summary:** Postponed

## 23.10.2018 - Requestor logical modules - Catch-up

**Participants:** JR, MB

**Summary:** Logical concepts of Golem Requestor Application architectures, persisted in https://docs.google.com/document/d/19MtGP6mQrS8BzOfE2jqVHSBPwYJtd96OvOw5PxuG61M/edit#heading=h.bdg90ydyrsrs **Section 3.1.**

## 23.10.2018 - Requestor logical modules - Brainstorm

**Participants:** MF, MB

Working session aimed at drafting component breakdown of Golem Requestor side implementation.

**Summary:** Notes persisted in https://docs.google.com/document/d/19MtGP6mQrS8BzOfE2jqVHSBPwYJtd96OvOw5PxuG61M/edit#heading=h.bdg90ydyrsrs **Section 3.3.**

## 22.10.2018 - Demand & Offer - Pricing

**Participants:** PJ, JR, MB

Attempt to resolve the problem of comparing service prices.

**Summary:** Idea of including an estimation request in Demand.
Updated https://docs.google.com/document/d/1tzMrhdBr9wiUXtSn1JO18MmIiP31dkMakdjStnF3eZY/edit# - "Service Price Estimating"


## 19.10.2018 - Provider logical modules - Brainstorm

**Participants:** MF, MB

Working session aimed at drafting component breakdown of Golem Provider side implementation.

**Summary:** Notes persisted in https://docs.google.com/document/d/19MtGP6mQrS8BzOfE2jqVHSBPwYJtd96OvOw5PxuG61M/edit#heading=h.bdg90ydyrsrs **Section 3.2.**