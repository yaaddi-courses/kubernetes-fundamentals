# Declarative configuration, charts and patches

**Covers:** Desired state, Declarative, Templating, Chart, Charts, Patch, Patches, Base64

## Say what you want, not how {#overview}
Kubernetes is different from a shell script. You do not list the actions to take. You describe the result, keep that description in files and let the system work towards it. Around this idea has grown a small vocabulary about writing, filling in and adjusting those files. The words below appear in most tutorials.

## Desired state {#desired-state}
The desired state is the description of what you want the cluster to contain: which applications, how many copies, which settings. It is stored in the cluster after you submit it. The actual state is what really exists at this moment. Controllers work all day to bring the second in line with the first.

## Declarative {#declarative}
Declarative means stating the goal and leaving the steps to the system. The opposite style is imperative, where you give orders one at a time. A declarative file can be applied twice with no harm, because the second time there is nothing left to do. It can also be reviewed and kept in version control like any other source file.

## Templating {#templating}
Templating means writing a file with blanks and filling them in later from a list of values. One template can then serve testing and production. It is powerful, but the file with blanks is often not valid YAML on its own, which makes mistakes harder to see.

## Chart {#chart}
A chart is the package format used by Helm. It is a folder with templates, a file of default values and a short description. You install a chart and override only the values that differ.

## Charts {#charts}
Public charts exist for databases, monitoring tools and many other programs. They save hours of writing. Read the default values before you install one, because they decide how much it asks from your cluster and what it exposes.

## Patch {#patch}
A patch is a short file that changes only a few fields of a full one. It names the object and the field to change. Kustomize uses patches in this way: the base file stays untouched, and the patch says what is different here.

## Patches {#patches}
With patches, every base file remains ordinary YAML that you can read and apply by itself. A production folder might hold one patch for the replica count and one for memory. Anyone can see the difference between environments at a glance.

## Base64 {#base64}
Base64 is a way of writing any data with 64 plain characters. Kubernetes stores Secret values in this form. It is not encryption. Anyone can turn it back into the original with a single command, so it hides nothing.

## A worked example {#example}
Suppose you want 2 copies in testing and 6 in production. With a template, the file says:

```text
replicas: {{ .Values.replicas }}
```

Each environment supplies its own number. With patches, the base file says 2, and production adds a patch that replaces it with 6. Both reach the same desired state.

Now see the loop at work. You declare 6. Two nodes fail and take 3 pods with them, so the actual state is 3. The controller sees a gap of 3 and creates 3 new pods. You did not type a command.

Try base64 yourself on a harmless word:

```text
echo -n "secret" | base64
c2VjcmV0
```

Running the output through `base64 --decode` gives back the word at once. That takes less than a second, which is why access rules and encryption matter.

## A common mistake {#mistake}
A common slip is changing live objects by hand. The files no longer match the cluster, and the next apply may undo your fix without warning. Change the file, then apply it.

## Key points {#key-points}
- The desired state is what you declare, and controllers chase it.
- Templating fills blanks, and patches change a complete base file.
- A chart is Helm's package of templates and values.
- Base64 is encoding, never protection.
