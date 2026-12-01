<p align="center">
  <a href="https://astrona.io/courses/podman">
    <img src="https://astrona.io/courses/podman/banner.svg" alt="Podman Fundamentals: course domains on Astrona" width="100%">
  </a>
</p>

# ATP027 — Podman Fundamentals

An Astrona **training path**: a course track that groups training series
(`ATSxxx`) as its domains. Each stage in `path.yaml` is one domain and points
at the repository that teaches it. Podman Fundamentals is an Astrona course,
not a certification exam, so the domains and weights are Astrona's own and
`examPreparation` is off. Podman was accepted into the CNCF (Cloud Native
Computing Foundation) as a Sandbox project on 21 January 2025.

The course is for beginners. It stresses the two ideas that set Podman
apart: no daemon, and no root needed. Linux is the default host; on macOS
and Windows, Podman runs inside a Linux virtual machine that `podman machine`
manages.

| Stage | Domain | Weight | Content | Status |
| --- | --- | --- | --- | --- |
| STG001 | Meet Podman | 10 % | [ATS142](https://github.com/astrona-io/ATS142) | Alpha, labs not yet run with `astrona test` |
| STG002 | Containers And Images | 20 % | [ATS143](https://github.com/astrona-io/ATS143) | Alpha, labs not yet run with `astrona test` |
| STG003 | Rootless Containers | 15 % | [ATS144](https://github.com/astrona-io/ATS144) | Alpha, labs not yet run with `astrona test` |
| STG004 | Building Images And Keeping Data | 15 % | [ATS145](https://github.com/astrona-io/ATS145) | Alpha, labs not yet run with `astrona test` |
| STG005 | Networking And Pods | 20 % | [ATS146](https://github.com/astrona-io/ATS146) | Alpha, labs not yet run with `astrona test` |
| STG006 | Toward Kubernetes And Services | 20 % | [ATS147](https://github.com/astrona-io/ATS147) | Alpha, labs not yet run with `astrona test` |

Lab runtime: every playground and lab is a QEMU virtual machine with Fedora
Cloud 45 (SELinux enforcing) and Podman 6.1.3 from the frozen Fedora 45
release repository; the learner works as the normal user `student` with
rootless Podman, a systemd user session (linger), pasta and Quadlet. Every
container image is pinned by tag and digest. The source for every fact is
the Podman documentation, <https://docs.podman.io/>.

The site picks it up through [astrona-content](https://github.com/astrona-io/astrona-content):
a file in `courses/` that points at this repository, and the content sync
builds the course — one section per stage, one module per `modules:` entry
of the stage repository's `astrona.yaml`, with the readings, playgrounds and
labs each module lists. The course file does not exist yet.
