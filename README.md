# Kubernetes Fundamentals

How a Kubernetes cluster actually works: pods, controllers, networking, storage, and the day-to-day commands that keep it running.

Part of the [Yaaddi](https://github.com/yaaddi-courses) course catalog — a
spaced-repetition flashcard course, ready to build and validate with the
standard Yaaddi course tooling.

## Simulated exams

`source/mocks/` holds 10 simulated exams for the KCNA (Kubernetes and Cloud Native Associate): 60 questions,
90 minutes, pass at 45. Domain weights (44/28/16/12) are from the CNCF curriculum, checked in December 2026.
The questions are original, not real exam questions. Exam rules change, so check the official
[KCNA page](https://training.linuxfoundation.org/certification/kubernetes-cloud-native-associate/).
This is study help, not an official or endorsed product. [Terms of Use](https://courses.yaaddi.com/terms/).

## Structure

- `meta.json` — course metadata (title, description, cover image, version)
- `source/` — authoring source (`meta.csv`, `units.csv`, `cards.csv`, images/media)
- the built `.zip` — generated from `source/` via `build_course_zip.py`

## Editing this course

```bash
python validate_course.py . --source
python build_course_zip.py .
```

See [yaaddi-courses/course-template](https://github.com/yaaddi-courses/course-template)
for the full authoring guide (`AUTHORING.md`) and card-format reference.

## License

Course content in this repo is licensed under
[PolyForm Noncommercial 1.0.0](LICENSE).
