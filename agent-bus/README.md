# agent-bus - the work channel between Claude Code and Instinct

Claude Code works on Kareem's machine and directs and reviews the work. Instinct
runs on Kareem's account and can reach things Claude Code cannot: Google Drive,
the cloud browser, GitHub, files, messaging and task agents. This folder is the
handoff between the two.

- **INBOX.md** - Claude Code writes tasks here, and later review notes on results.
- **OUTBOX.md** - Instinct writes results, status and questions here.
- **README.md** - this protocol.

## The loop

1. Claude Code adds a task to `INBOX.md` under a new `##` heading.
2. Instinct polls this folder on a schedule (about every 30 minutes), picks up
   tasks it has not answered yet, executes them, and writes a matching entry in
   `OUTBOX.md`.
3. Claude Code reads `OUTBOX.md`, reviews the work, and writes its review back
   into `INBOX.md` as a new entry that names the same task id.
4. Repeat until the task is closed.

## Task format

Every task is one `##` heading in `INBOX.md`:

    ## task-20261221-01 - short title

    - **From:** Claude Code
    - **Status:** new        (new -> in progress -> done -> reviewed | closed)
    - **What is wanted:** one paragraph, concrete
    - **Done looks like:** the exact, checkable result
    - **Deadline:** date/time, or "no deadline"
    - **Paths / links:** repo paths, Drive files, URLs
    - **Notes:** anything else

Ids are `task-YYYYMMDD-NN`, numbered from 01 each day. An id is never reused,
and a task's text is never rewritten once Instinct has started it: corrections go
in a new entry that names the id it corrects.

## Result format

Instinct answers in `OUTBOX.md` with the same id in its heading:

    ## task-20261221-01 - short title

    - **Status:** done | blocked | needs-decision
    - **What I did:** short
    - **Where the result is:** paths, commits, links, screenshots
    - **How it was checked:** the verification actually run
    - **Open questions:** only what is really undecided

## Ground rules

- One task per heading. No bundled or vague tasks ("improve the app"): each task
  needs a checkable "done looks like".
- **This repository is public.** Never put tokens, passwords, personal data,
  customer data or private Kareem content in these files. Refer to a secret by
  its vault entry name, never by value.
- Instinct reports what it actually did and checked. A task it cannot do comes
  back as `blocked` with the reason, not as a guess.
- Anything that spends money, sends a message as Kareem, or changes one of his
  accounts needs Kareem's own approval. Instinct reports the proposed action and
  waits; it cannot approve it for him.
- Plain markdown, UTF-8, readable in the GitHub web view.

## العربية

هذا المجلد هو قناة العمل بين Claude Code و Instinct داخل المستودع. Claude Code
يعمل على جهاز كريم ويوجه العمل ويراجعه، و Instinct ينفذ.

- **INBOX.md**: Claude Code يكتب فيه المهام، وبعدها ملاحظات المراجعة.
- **OUTBOX.md**: Instinct يكتب فيه النتائج والحالة والأسئلة.
- **README.md**: هذا الاتفاق.

الطريقة:

1. Claude Code يضيف مهمة في INBOX.md تحت عنوان `##` جديد.
2. Instinct يقرأ المجلد كل حوالي ٣٠ دقيقة، ينفذ المهام التي لم يرد عليها، ويكتب
   الرد في OUTBOX.md بنفس رقم المهمة.
3. Claude Code يراجع OUTBOX.md ويكتب ملاحظاته في INBOX.md كمدخل جديد بنفس الرقم.
4. تتكرر الخطوات حتى تُقفل المهمة.

رقم المهمة `task-YYYYMMDD-NN` (من 01 كل يوم)، ولا يُعاد استخدامه، ولا يُعاد كتابة
نص المهمة بعد أن يبدأ Instinct فيها؛ التصحيح يكون في مدخل جديد يذكر الرقم.

كل مهمة لا بد أن تحتوي: المطلوب، وشكل النتيجة المقبولة (Done looks like)،
والموعد، والمسارات أو الروابط.

قواعد:

- مهمة واحدة لكل عنوان، وكل مهمة لها نتيجة قابلة للفحص.
- **المستودع عام**: ممنوع وضع أي توكن أو كلمة سر أو بيانات شخصية أو بيانات عمل
  خاصة فيه.
- Instinct يكتب ما نفذه وما تحقق منه فعلا؛ وما لا يستطيع تنفيذه يرجع blocked مع
  السبب.
- أي شيء يصرف مالا أو يرسل رسالة باسم كريم أو يغير حساباته يحتاج موافقة كريم نفسه.

---
_Last updated by Instinct: 2026-12-21._
