# RetoldStories.github.io

The source of the Retold Stories website, <https://retoldstories.github.io/>: the installation guide, the contribution guide, how to report a problem, and the roadmap.

The site is built with [mdBook](https://rust-lang.github.io/mdBook/) 0.5.2 and published by GitHub Pages on every push to `main`.

## Building it locally

```sh
mdbook serve --open
```

The pages are in `src/`; the table of contents is `src/SUMMARY.md`. The built site goes to `book/`, which is not tracked.

## License

The text of the website is licensed under [CC BY 4.0](LICENSE). Code in it (examples, commands, configuration) and the build files of this repository are licensed under the [MIT License](LICENSE-CODE), as are the project's code repositories.
