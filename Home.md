> Welcome to the axios-mock-server wiki!

<details>
<summary><b>Table of contents</b></summary>

- [Commit Message Guidelines](#commit-message-guidelines)
- [How to publish axios-mock-server to npm](#how-to-publish-axios-mock-server-to-npm)

</details>

## Commit Message Guidelines

コミットメッセージの書式については [Conventional Commits](https://www.conventionalcommits.org/) の Examples や [Angular](https://angular.io/) のガイドラインを参考にしてください。

- References:
  - [Conventional Commits](https://www.conventionalcommits.org/)
  - [Commit Message Guidelines | angular/CONTRIBUTING.md](https://github.com/angular/angular/blob/master/CONTRIBUTING.md#-commit-message-guidelines)

## How to publish axios-mock-server to npm

[axios-mock-server](https://www.npmjs.com/package/axios-mock-server) は以下の手順で [CircleCI](https://circleci.com/) から公開します。

1.  `develop` ブランチに切り替え

    ```sh
    $ git checkout develop # Or `git switch develop` (Git version >= 2.23.0)
    ```

2.  [standard-version](https://www.npmjs.com/package/standard-version) を利用してバージョンの変更と `CHANGELOG.md` の書き出しを行う

    - バージョンをコミットメッセージから自動で判定する場合

      ```sh
      $ npm run release
      ```

    - バージョンを指定する場合

      ```sh
      # Major release
      $ npm run release -- --release-as major

      # Minor release
      $ npm run release -- --release-as minor

      # Patch release
      $ npm run release -- --release-as patch
      ```

      - Reference: [Release as a target type imperatively like `npm version`](https://github.com/conventional-changelog/standard-version#release-as-a-target-type-imperatively-like-npm-version)

3.  `develop` ブランチをプッシュし `master` ブランチへプルリクエストを作成

    ```sh
    $ git push origin develop
    ```

    - Link: [Comparing master...develop · m-mitsuhide/axios-mock-server](https://github.com/m-mitsuhide/axios-mock-server/compare/master...develop)

4.  プルリクエストがマージされたのを確認し `master` ブランチを `develop` ブランチにマージ

    ```sh
    $ git fetch
    $ git merge origin/master --ff # Should be a fast-forward merge
    ```

5.  コミットにタグを追加してプッシュ

    ```sh
    $ node_modules/.bin/standard-version --skip.bump --skip.changelog
    $ git push --follow-tags origin develop
    ```

6.  [CircleCI](https://circleci.com/) で `publish` ジョブの結果を確認

    - Link: [CircleCI Jobs](https://circleci.com/gh/m-mitsuhide/axios-mock-server)

7.  公開されたパッケージの表示を確認

    ```sh
    $ npm info # Or `npm info axios-mock-server`
    ```

8.  `CHANGELOG.md` の内容を元にリリースノートを作成

    - Link: [Releases · m-mitsuhide/axios-mock-server](https://github.com/m-mitsuhide/axios-mock-server/releases)
