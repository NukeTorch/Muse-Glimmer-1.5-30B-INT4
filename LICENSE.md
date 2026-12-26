# NukeTorch License for NukeTorch Glimmer Edition 2.0

> **In short.** This summary is not the license; the text below is.
> - These terms are for the engine. The server and the client library are under Apache 2.0.
> - Free for personal use, for schools and universities, and for businesses and other organizations that, with their affiliates, have less than US$10 million in revenue and fewer than 250 people.
> - On up to 250 machines, each machine working alone. Joining machines into one system needs NukeTorch Enterprise.
> - You may measure it and publish the results. If You qualify, You may ship the unmodified package inside Your own product: display "Powered by NukeTorch", link this license, and each of Your users needs their own license.
> - You may not modify it, reverse engineer it, or pass it on in any other way.
> - You may not offer its function itself to others: access to its API, or running, serving or fine-tuning models for them.
> - Everyone else may evaluate it for 30 days, then needs a commercial license: contact@nuketorch.ai.

Copyright (c) 2026 NukeTorch, Inc. All rights reserved. Patents pending.

## 1. What this covers
"Software" means **NukeTorch Glimmer Edition 2.0**: the NukeTorch engine program `nuketorch-engine` (SHA-256 `2a3f0d10ec0a2685a25a3208627447fa57ad674666ac530b50c32a99aa623359`) and the files delivered with it in its official package, and any further download the Licensor offers for it at the official download, such as benchmark data, but not models or model weights, which keep the license stated with them. Third-party data in such a download keeps its own license (section 9). A product under section 4.3 need not include a further download. The benchmark materials that the program writes out (its benchmark scripts, prompts and report generator, in source form) are not the Software: they carry their own notice. Signing the program again for Your own machines is not a modification, and the program signed again is still the Software although its SHA-256 changes.

"Licensor" means NukeTorch, Inc (a Delaware corporation).

"You" means the person or organization using the Software, together with its affiliates: every entity that controls it, is controlled by it, or is under common control with it. Control means ownership of substantially all the assets of an entity, or the power to direct its management and policies by vote, contract or otherwise. An investment fund that holds half or less of a company is not its affiliate. Your own people, meaning those who work for You or Your affiliates as employees or contractors, and the students of a school or university, using the Software on Your machines for Your work, are part of You, not others; giving them a copy for that work is not distributing it.

"Official download" means https://nuketorch.ai or the Licensor's release page that it names. This license is published at the official download.

"Machine" means one computer, physical or virtual, on which the Software is installed or runs. Each virtual machine or container counts as one machine, and a virtual machine that uses more than one physical computer counts as each of them.

The open parts of the package are not the Software and are not under this license: the server and the client library, meaning everything in its `source` folder, including `nuketorch_api.h`, except third-party parts under their own licenses, and the two files built from them, `nuketorch-server` and `libnuketorch.dylib`. They are under the Apache License 2.0, in the files `LICENSE-APACHE` and `NOTICE`. That license gives no right to the Software. Running the Software through the open parts, changed or not, is use of the Software, and the API they serve with it is its API. Section 6.4 does not limit changes You make to the open parts under their license.

This license does not cover NukeTorch Enterprise or any other NukeTorch software.

## 2. Accepting this license
By installing or using the Software You accept this license. Accepting through an installer, or through an option that skips the question, is the same acceptance, given by the person who chose it or whose own yes it passes on. If You do not accept it, do not install or use the Software. If You accept it for an organization, You confirm that You can bind that organization.

## 3. Free use
The Licensor grants You a free, non-exclusive, non-transferable license, with no right to sublicense, to install and run the Software if You are one of:
1. an individual, for personal use. Use for an employer, or for an organization that directs Your daily work as its staff, is that organization's use, not personal use. Work for clients is an individual's own business, as a freelancer or a one-person business, and falls under 3.3;
2. a school or university, public or private, recognized under the law of its country as a school, college or university, for its own work;
3. a business or other organization of any kind, other than a government entity or an international organization, for any of its work, including a non-profit, a freelancer or a one-person business, that with its affiliates has less than US$10,000,000 in revenue **and** fewer than 250 people.

Free use under 3.1 covers one person: several individuals who use the Software together for an organization's work are that organization, not individuals. Free use under 3.2 covers only the school or university itself; its affiliates qualify only under 3.3.

Revenue means all income from all sources, before costs. People means everyone who works for You and Your affiliates, as employee or contractor, directly or through another firm. Revenue and people are counted over the last 12 months, or since You began, scaled to 12 months; people at the highest count in that period; other currencies at the average rate for that period. You are tested when You first use the Software, at the end of each fiscal year, and on the day another organization takes You over or You join a group. That organization may go on only if it qualifies, or gets a commercial license within 90 days.

Your license covers machines that You own, or rent and control, for Your own work. Someone may install and run the Software on those machines for You, under Your license; You answer for what they do. For work You do for a client, what the client receives decides. If it is Your own work, made with the Software as a tool, such as a report, a design or a finished product, that is Your own use. If it is mainly the Software's own run on the client's input, such as their recordings transcribed, their model fine-tuned or their requests served, that is offering what the Software does (section 6.7), whatever Your size. A product or service of Your own that section 6.7 allows stays allowed. Running it on someone else's machine, such as a client's or a tenant's, needs that person's own license. This license covers up to 250 machines of any kind, physical or virtual: counted across You and Your affiliates, no more than 250 machines may have the Software installed or running at any one time. More machines need a commercial license, whatever Your size. A school or university that needs more may ask the Licensor: contact@nuketorch.ai.

Each machine works alone. Within that limit You may run the Software on as many machines as You like, and each copy serves the work of the machine it runs on. This license does not allow copies on more than one machine to be joined into one system: one model, one service or one training run spread over more than one machine; copies pooled, routed, scheduled or coordinated together by anything You write or anyone's tool, except as this paragraph says below; or the results of several copies combined as one run. Outside those cases, the test is who decides: work that a person gives to a machine ahead of time is separate work; a program that picks the machine, splits work across machines or combines their results as one run makes one system. A load balancer, gateway, queue or scheduler that chooses which copy serves a request, or splits or combines work between copies, joins them into one system. A tool that hands a whole separate job to a machine a person named for it, and takes that job's own result back, does not; nor do tools that only install, update, start, stop, watch or report on each machine, or measuring several machines and publishing their separate results side by side. Robots or other physical devices that act in the world, each served by its own machine, do separate work even when one tool directs the fleet, as long as each device's work goes only to its own machine, and no program moves the Software's work from one machine to another or combines the copies' results as one run. Virtual machines or containers on one physical computer are one machine for the rule against joining copies into one system; each still counts toward the 250. One system needs NukeTorch Enterprise, under its own Multi Machines license, whatever Your size; a commercial license for this Software alone does not allow one system.

Government entities (other than a public school or university under 3.2), including companies owned by a government, international organizations, and anyone else not listed above, receive a free, non-exclusive, non-transferable license, with no right to sublicense, to install and run the Software for evaluation only, and then need a commercial license. Evaluation means testing, not production use or work for others. It is 30 days in total, for all versions and editions of NukeTorch, including NukeTorch N and this one, from Your first use. After that, stop using the Software and delete it unless You have a commercial license. Every other section applies during evaluation.

A commercial license for this Software, NukeTorch Enterprise (Multi Machines) and permission to distribute the Software can be requested from the Licensor: contact@nuketorch.ai.

If You stop qualifying, You have 90 days, from the day of the test You did not pass, or the day a confirmation under section 11 was due and not given, to obtain a commercial license or stop using the Software and stop shipping it. Copies You shipped under section 4.3 stay with their users, under their own license. Copies You shipped with the Licensor's permission keep running as that permission says.

You may end this license at any time by deleting the Software.

## 4. What You may do
1. Use everything the Software produces, apart from the benchmark materials, which their own notice governs. The Licensor claims nothing in Your other outputs.
2. Measure the Software and publish the results, stating the Software version, the machine, the model and the settings.
3. Include the complete, unmodified official package in Your own product and give it to that product's users, without asking the Licensor, if You qualify under section 3.1 to 3.3, You show the words that section 5 requires, and Your product tells its users that this license applies to them, with a link to it. Shipping the Software to them does not license them. Each user holds this license directly, the same as if they had downloaded the Software themselves: they must qualify under section 3 or get a commercial license. Your product must not accept this license for them. It may show this license and pass on its user's own yes; it must never give a yes the user did not give. Your product's installer may fetch the complete official package from the official download for its user instead of carrying it; that is including it. Your own product must add significant functions of its own. A product whose value comes entirely or mainly from the Software is not Your own product. A product whose main use is to let its users pick which models to run, serve or train, from a list or from their own files, such as a model runner or an inference server, is not Your own product for this section; it needs the Licensor's permission under section 4.4.
4. Distribute the Software in any other way only with the Licensor's prior written permission, which may carry its own terms; an email from contact@nuketorch.ai counts as written. To distribute means to give anyone other than You a copy, or to make one reach them, by any means: a file, an installer, a script that downloads it for them, a disk or machine image, a machine set up in advance, a mirror or a store. Without section 4.3 or that permission, Your product may only require the Software and tell its users to install it themselves from the official download; it must tell them that this license applies, with a link to it, and must not accept it for them. It may show this license and pass on its user's own yes; it must never give a yes the user did not give.

## 5. Powered by NukeTorch: a condition of this license
You may do any of the following only if You prominently display the words "Powered by NukeTorch", with a link to, or the address of, https://nuketorch.ai, where the people You reach can see them:
1. ship the Software inside a product under section 4.3 or 4.4;
2. run a product or service for others on the Software, including over a network;
3. stream the Software's output live to others;
4. offer anyone a product or service that requires, uses or works with the Software, however small that part of it is.

The words belong where those people look: on the page where the product or service is offered or described, and in its documentation or README; on screen or in the description for a stream. Words that are not prominent, or placed where the people You reach do not look, are missing. Showing the words is a condition of this license: if they are missing, that is a breach of this license. You have 30 days after the Licensor tells You to add them, once for each product, service or stream; if You add them in time, the breach is cured. After those 30 days, or if the words go missing again, You have no license for that product, service or stream from that day: stop using the Software in it and stop shipping it. Your license for Your other uses continues.

Show the words exactly as written, set apart from Your own product's name and logo. If the Licensor asks You to stop showing them for a product, stop; that product then needs no words. Do not suggest that the Licensor endorses Your product.

## 6. What You may not do
1. Reverse engineer, decompile or disassemble the Software, or extract its kernels, shaders or compiled programs, or the data sealed inside the program or any key that protects it, except where the law allows it despite this term. This does not reach the benchmark materials that the program writes out, third-party data (section 9), or the data and models You gave the Software.
2. Modify the Software or make derivative works of it. Editing `run.zsh` to configure Your own use is not a modification.
3. Sell, rent, lease, lend, sublicense or redistribute the Software, in whole or in part, except as sections 4.3 and 4.4 allow. Link to the official download instead.
4. Remove or change any copyright, patent or license notice, or any feature that identifies the Software, such as its name and version in its messages and API responses. Section 4.1 does not allow removing them.
5. Bypass any license or eligibility check.
6. Copy, extract or reverse engineer any part of the Software to build an engine for running or training AI models. Building Your own engine from Your own work, with nothing taken from the Software, is not a breach; joining copies of the Software across machines is not building Your own engine. Measuring the Software and publishing the results under section 4 is never a breach.
7. Offer others what the Software does, paid or free, under any name: access to its API, or the running, serving or fine-tuning of models for them, on Your machines or anyone's, where what they get is mainly the Software's own work. That needs a commercial license whatever Your size. A product or service of Your own that adds significant functions of its own, where what others get is mainly Your own work and the Software is one part inside it, is allowed under section 5. A front end, proxy, gateway or wrapper whose main use is to give others the Software's API or serving is the Software's own work, not Yours.
8. Join copies of the Software on more than one machine into one system, as section 3 describes.

## 7. This version only
This license covers only the version named in section 1. Later versions may carry different terms. The Licensor may change the terms of this version only to cure a legal defect, with 30 days' notice at https://nuketorch.ai. The Licensor owes no updates and no support.

## 8. Ownership
The Software is licensed, not sold. The Licensor keeps every right not granted here; nothing is granted by implication, estoppel or otherwise. Apart from what the Apache License 2.0 grants for the open parts, under the patents and patent applications that the Licensor owns or has the right to license, You receive only what is needed to run the Software as delivered, while this license lasts. Section 6.6 says what does not break this license; it grants no patent right to build an engine. No trademark license is granted, except to show the words "Powered by NukeTorch" as section 5 requires.

## 9. Models, third-party parts and data
Models, third-party components and third-party data keep their own licenses, which apply to You directly. Section 6 does not limit what their own licenses allow. The notices of third-party components and third-party data are in the licenses folder of the package; a further download that holds third-party data carries its notice with it. Data that the Software downloads for You from someone else, at Your request, comes from them under their terms; the Licensor does not provide it. Models are not part of the Software. The package carries no model. You are responsible for having the right to use each model You load. What You make with a model, such as answers, transcripts, actions or fine-tuned adapters, may come under that model's license as well.

The Software sends no data to the Licensor.

## 10. Feedback
If You give the Licensor feedback, You grant the Licensor a free, perpetual, irrevocable, worldwide right to use it in any way, with no obligation to You.

## 11. Confirming eligibility
If asked, no more than once a year, You will confirm in writing within 30 days that You qualify under section 3. For an organization, an officer signs the confirmation. The Licensor keeps what You send confidential. If You do not confirm, You no longer qualify.

## 12. Ending
This license is one grant: breaking any part of it is breaking the license. If You break section 6.1, 6.2, 6.3, 6.6, 6.7 or 6.8, or bring a patent claim over the Software against the Licensor, its affiliates, the owner of its patents or anyone using the Software, this license ends at once, with no time to cure. If You qualify under section 3.1 to 3.3 and ship the complete, unmodified official package inside Your own product, but the words of section 5 or the notice to its users are missing, that is a breach, but not a breach of section 6.3, and it does not end this license at once. Missing words, in every case of section 5, are handled by section 5 alone: You lose the license for that product, service or stream, not for the rest. For any other breach, including a missing notice to users, the first time it ends if You do not fix the breach within 30 days after the Licensor tells You; if You break it in the same way again, it ends at once. When it ends, stop using the Software and delete every copy.

Sections 6, 8, 10, 12, 14, 15, 16 and 17 continue after this license ends.

## 13. Assignment
You may not transfer this license. The Licensor may transfer this license and all its rights under it to a successor or to anyone who acquires the Software, without notice.

## 14. No warranty, limited liability
TO THE EXTENT THE LAW ALLOWS: THE SOFTWARE AND EVERYTHING IT PRODUCES ARE PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, INCLUDING MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, ACCURACY AND NON-INFRINGEMENT. WHAT A MODEL ANSWERS, TRANSCRIBES OR DECIDES CAN BE WRONG; YOU CHECK IT AND YOU ANSWER FOR ITS USE. THE SOFTWARE IS NOT MADE OR TESTED FOR USES WHERE A FAILURE CAN CAUSE DEATH, INJURY OR DAMAGE TO PROPERTY; IF YOU USE IT TO DIRECT ROBOTS OR OTHER DEVICES, YOU DO SO AT YOUR OWN RISK AND WITH YOUR OWN SAFEGUARDS. THE LICENSOR IS NOT LIABLE FOR ANY INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL OR PUNITIVE DAMAGE, OR FOR LOST PROFITS OR LOST DATA, WHATEVER THE LEGAL GROUND, AND ITS TOTAL LIABILITY IS LIMITED TO US$100 OR THE FEES YOU PAID THE LICENSOR FOR THE SOFTWARE IN THE LAST 12 MONTHS, WHICHEVER IS HIGHER. NOTHING HERE LIMITS LIABILITY THAT THE LAW DOES NOT ALLOW TO BE LIMITED.

## 15. Your products
If You are an organization, You will defend the Licensor against claims by others that arise from Your products or services or from Your breach of this license. This does not cover claims that the Software itself, as delivered, infringes someone's rights.

## 16. Court orders
A breach of section 5 or 6 can cause harm that money cannot repair. The Licensor may ask a court to stop it, without posting a bond where the law allows.

## 17. Law and general terms
Delaware law governs this license, without its rules on conflicts of law. The United Nations Convention on Contracts for the International Sale of Goods does not apply. Disputes go to the state or federal courts in Delaware, unless the law where You live requires otherwise. For a government entity, sections 15 and 17 apply only as far as its law allows.

The Software is commercial computer software. Government users receive only the rights in this license.

You will follow the export and sanctions laws that apply to You. You may not use the Software in, or send it to, a country under a United States embargo, or send it to anyone on a United States sanctions list.

Notices to the Licensor go to contact@nuketorch.ai. Notices to You go to the contact You gave the Licensor, or are posted at https://nuketorch.ai.

This license, and any written permission or commercial license from the Licensor, are the whole agreement about the Software. Where they differ, the written permission or commercial license wins. If a court finds part of it unenforceable, the rest stays in force. If the Licensor does not enforce a term at once, it has not given that term up.
