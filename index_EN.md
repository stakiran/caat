# CaaT (Communication As A Task)
[Japanese](index.md) | [English](index_EN.md) | [GitHub](https://github.com/stakiran/caat)

If you want to work asynchronously, turn communication into tasks.

## Background
- If you want to work asynchronously, communication also has to be asynchronous
- But asynchronous communication is difficult
    - In reality, many teams are "returning to the office" or "remote but with lots of online meetings"
    - For example, is it possible to have absolutely no meetings for a day, or no meetings for a week?
        - Probably not

## Solution
Adopt principles that enable asynchronous communication.

That is Communication As A Task.

## Communication As A Task
**CaaT (Communication As A Task)** means treating communication as tasks.

### Structure
- Communication means working through the "topics" prepared in a single "space"
- One "space" contains n "topics"

```
- Space
    - Topic 1
    - Topic 2
    - ...
```

### Topics
- A **topic** indicates a single theme
- A topic is a task. In other words:
    - It has states: not started, open (in progress), and closed (done)
    - It is always put into words, and therefore recorded and displayed as text

### Space
- A **space** is a collection of n topics
- It has a cursor that indicates which topic is currently being discussed
    - This is called the **communication cursor**
- A space has an **expiration**
    - As described later: in synchronous settings it's "until the meeting ends," and in asynchronous settings it's "until the specified period ends"

An example is shown below.

```
# Space 1
- [X] Topic 1 (closed)
- 👉️[ ] Topic 2 (open)
- [X] Topic 3 (closed)
- Topic 4 (not started)
```

The space above has four topics, and the conversation is currently on Topic 2. Topics 1 and 3 are already closed, leaving Topics 2 and 4. Topic 4 hasn't been touched yet. Topic 2 is probably important, or perhaps it's getting lively.

### Communication
In CaaT, communication is defined as **working through all topics that exist in a space**.

That means, to communicate, you must go through the following:

- 1: Create the space. Make a space.
    - List the topics
    - Decide the expiration
    - Decide the method (synchronous? asynchronous?)
- 2: Coordinate. Let stakeholders know about the space.
- 3: Work through it. Participate in the space according to the agreed method and work through the topics.
    - Since topics are tasks, **always keep in mind that you must close them**

## CaaT and asynchronous communication
If you follow CaaT, communication becomes roughly equivalent to "working through tasks," which makes it easier to tackle asynchronously.

That's because communication can be reduced to "providing information and making decisions for each topic." More precisely, it is a model intentionally designed to be understood that way. With this model, **we** adapt so that work, small talk, and all forms of communication can be completed within it.

There's a concept called Fit To Standard (we adapt to the standard way of doing things), and CaaT does exactly that by defining a standard for communication.

## CaaT TIPS
A miscellaneous set of tips that are useful when practicing CaaT.

### One page per space
In CaaT, you need some way to represent a space where n topics are listed.

The following tools help:

- Wiki. Create 1 space per 1 page
    - Example: Cosense
- Notes. Create 1 space per 1 page, or 1 note, or 1 file
    - Example: Google Docs, Notion, Box Notes
- Ticket. Create 1 space per 1 ticket
    - Example: GitHub Issues
- Board. Create 1 space per 1 board
    - Example: Miro

If possible, it's best to use something that **multiple people can edit simultaneously in real time**. Otherwise, edit conflicts will occur and it won't be practical. With older wikis like MediaWiki, this is likely impossible. Tools that stack comments (like ticket tools) don't have edit conflicts, but they're hard to use because they don't update in real time.

Boards aren't bad, but they're too two-dimensional and overly visual, making it hard to focus on CaaT, so I don't recommend them.

With that in mind, in practice it's either a modern wiki like Cosense, or notes.

### How to do CaaT synchronously
CaaT can also be used for traditional, synchronous communication—from casual conversations to meetings.

Specifically, keep these three points in mind:

- Always project the space
- Update the space, and especially aim to close each topic
- Handle only the topic that the communication cursor points to

Also, traditional roles map like this:

- Facilitator
    - Operates the communication cursor
    - Stays mindful of closing the topic the cursor currently points to, and reminds the group whether to close it or skip it, etc.
- Timekeeper
    - With the premise that you want to close all topics before the meeting ends, manages time allocation and reminds as needed
- Meeting organizer
    - Creates the space, especially by listing topics and/or collecting them from everyone
- Decision maker
    - Stays focused on reaching a conclusion per topic. Even a decision like "We can't judge yet, so let's watch for three weeks" is fine. In any case, to close it for now, some form of decision must be made

In real time, you should end up with at least an "updated space." Looking at it, you can tell how each topic was worked through in that meeting.

Because it's synchronous, you don't have to write detailed notes per topic in real time. If you write a one-line summary of the decision, it will be easier to review later. Either way, post-hoc notes like minutes are fine. Of course, you can also rely on AI or recordings.

If you want next actions, it's a good idea to always add a topic at the very end called "List next actions."

### How to do CaaT asynchronously
Simply create a space and share it.

During the expiration period, stakeholders will access it at their own pace to read and write. Therefore, what's important is **getting stakeholders to show up autonomously so that all topics are worked through within the expiration period**. Explaining this part would take more than a whole book, so I'll omit it, but in short you have two choices: build each person's autonomy (self-management), or simply provide care in the form of follow-ups and reminders.

The main point CaaT wants to make is that the prerequisite for doing asynchronous communication like this is "turning communication into tasks." Specifically: create a space, list topics, set an expiration, and aim to work through all topics. That's the mindset you should adopt. Once you adopt it, the rest reduces to how you operate it—tools and management (especially self-management).

Another important point is **leaving a text trail of the back-and-forth for each topic**. Unlike synchronous methods such as meetings, you don't know who will read what, when, or how far they'll write. So that anyone can write, anytime, as much as needed, you must preserve the entire history of the exchange. Of course, it's also a problem if people leave behind unorganized, memo-like junk. Balancing what to keep is important. This point is explained next under topic-oriented thinking.

### Topic-oriented thinking
**Topic-oriented thinking** is the idea of handling one topic on one page.

As an example, let's say Person A and Person B do a 1on1 using CaaT—for January 2026. Suppose the space looks like this:

- January 2026, 1on1, A and B
- Space:
    - Small talk 1
    - Small talk 2
    - Withdrawing from Project P1
    - Project P2 looks like it's about to start, so a quick early discussion
    - Discussing a strategy for A's promotion
    - Consulting about repairing the relationship between C and D on P1, or transferring one of them

If you were to do this 1on1 asynchronously, you'd create a page for each topic above. You should end up with six pages.

For example, on a page called "Small talk 1," within the scope of this 1on1, you would both write casual, trivial conversation. Of course, since you have to close it at some point, you decide some criteria—e.g., close it once it reaches 30 lines. Either person can also propose, "Shall we close this soon?" As the name suggests, small-talk pages should be handled casually.

On the other hand, the four pages below that will probably involve heated discussion. However, since this is the January 2026 1on1, it can't go on forever. Even though it's asynchronous, you'll likely keep updating it relatively intensively, and at some point the decision maker (manager B) will propose a path to closure.

Here are some anticipated Q&As.

- Q: Is there any point in doing a 1on1 asynchronously in the first place?
    - Ans: Yes
    - If you treat a 1on1 as an exchange of information, asynchronous can actually be easier
    - But if you treat it as a "rich activity" that includes nonverbal communication, there's no point in doing it asynchronously
- Q: Why not just create six sections or blocks within this one 1on1 page? Isn't creating six pages overkill?
    - Ans: No. **You should always create pages**
    - Because in topic-oriented thinking, you treat pages as components and expect reusability or future updates. Anyone who knows programming should understand the value of extracting reusable units such as functions, classes, modules, and libraries. You do the same for topics in general
- Q: If you always create pages, won't titles conflict? For example, "Small talk 1" is too generic as a title
    - Ans: Exactly. That's why you need to separate namespaces
    - There are only two ways to do this
    - One is to qualify the name within the wiki or notes space where everyone lives. For example, "Small talk 1 (2026-01_A-B)" would avoid collisions. Of course, the name (page title) becomes long and noisy
    - The other is to separate where you live. For example, if you create a workspace that only A and B can access, there will be no collisions—or even if there are, they'll be easier to handle