Welcome to the WeirdPress wiki!

For now there's not much to see. The project is in pre-pre-production phase.

This page may change completely one day to the next.

Feel free to contact me to tell me I'm insane.

# Goals

If you're a developer or a sysadmin who had to deal with WordPress, many things may annoy you.

The tl;dr would be that WordPress's core still carries with it its origins as a PHP4 project.

This complicates maintenance, safety (no namespaces, core files in front-facing folders, ...), probably performance (no asynchronous PHP operations outside some weird AJAX, ...) & efficiency (too many operations or calls are repeated), and functionality (MySQL/MariaDB is fine as the only supported RDBMS, but it could be time to support other DBs).

And other weird things like still having jQuery and PHP 5.x support.

Native WeirdPress themes would follow MVC.

Paradoxically, the goal of the "Weird" version is to be more "normal" than the "Word" one.

The various (tentative) milestones would be:
 * v0.05: establish an object model compatible with the current WordPress
 * v0.1: implement basic objects
 * v0.2: support most functions used by the themes, the template hierarchy, ...
 * v0.3: decide what to do for the admin panel (help wanted, I suck at this)
 * v1.0: drop-in replacement for simple installations, without Gutemberg or plugins
 * v2.0: support the WordPress plugin API
 * v3.0: establish a WeirdPress plugin API and move the WordPress compatibility classes to such a plugin
 * v3.x: adding "base" performance plugins (caching, query grouping, ...) as WeirdPress plugins
 * v4.0: ???
 * v5.0: PROFIT!

# Questions you could ask

## Ok but how?

By drawing energy from the collective pool fed by people who are kinda disappointed with the current WordPress, while recognizing its strengths and usefulness. I'm sure many talented Automattic devs would like to do a "next-gen" version (and they may even already be working on it in secret), so it's not a project against them.

## Is it doable?

Probably not. We'll see.

## lol you don't know WordPress

Yeah, compared to some hardcore devs my knowledge is only surface-level, but I'm expecting to learn a lot during this.

That being said I've used and hosted WordPress-based websites for about 15 years. I wrote [some tips](https://gist.github.com/Ruzgfpegk/4fd666180e40bb8a0e0608ad35fb5a88) recently.

## Is a company paying you to work on this?

No. Not yet, anyway.