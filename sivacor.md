---
# Page settings
layout: default
keywords:
comments: false
permalink: /sivacor/

# Hero section
title: Self-certify your package with SIVACOR
description: Optional, but recommended. Run and self-certify your package on an independent server before you submit it.

# Page navigation
page_nav:
    prev:
        content: Preparing the package
        url: '/package-howto/'
    next:
        content: Uploading to Zenodo
        url: '/zenodo/'
---
[SIVACOR](https://sivacor.org) runs your replication package on a clean, independent machine and returns a digitally signed copy of it, together with its output, with a record that the code ran from start to finish without manual intervention.

It is a pilot service run by researchers at Cornell University, the National Center for Supercomputing Applications, and the University of Illinois.

Certification is **optional**: packages that are not certified are reviewed as usual.

# Why you should do it

- **Speed.** We don't have to set up your environment and run your code. We only check the README, the authenticity of the SIVACOR record, and the output against your paper.
- **Fewer revisions.** You find out before we do if the code depends on something that exists only on your computer, such as a missing file, an absolute path, or a package you forgot to list.
- **A public record.** The signed record is published with your package, so any reader can verify that the code ran.

Certification shows that your code runs and produces some output. It does not show that the output matches your paper, or that the README and data citations are complete. We still review these, and may still ask for revisions.

# Can your package use SIVACOR?

It can if all of the following are true:

- It uses only **Stata, R, MATLAB (including Dynare), or Julia**. See the [available versions](https://docs.sivacor.org/docs/images). You can use more than one of these in sequence, but one application cannot call another (for example, R from within Stata).
- Each application runs **from a single main script**, without manual steps. `make`, `snakemake`, and shell scripts are not supported.
- The archive you upload is **at most 5 GB**, and the code runs in **less than 7 days**. Disk space is also limited: see the [eligibility page](https://docs.sivacor.org/docs/step0-eligibility).

If your package uses confidential data, please also read the next section.

# Can you use SIVACOR with confidential data?

In some circumstances, you may be able to run your code on SIVACOR with confidential data. You can specify the confidential files to be excluded from the certified package SIVACOR produces, so that they will not be distributed. However, we need to verify those files, so this solution is feasible only if you can share the data with us as well. We need our own copy to verify that their checksums match those in the SIVACOR record. If you cannot share the data with us, [simulated data]({{ site.baseurl }}/synthetic-data/) are the best solution.

<div style="overflow-x: auto; margin-bottom: 1.25rem;">
<svg viewBox="0 0 650 556" role="img" aria-labelledby="sivacor-flow-title sivacor-flow-desc" style="display: block; width: 100%; min-width: 560px;" font-family="'Noto Sans', sans-serif" font-size="13.5" fill="#263a52">
<title id="sivacor-flow-title">Can you use SIVACOR with your data?</title>
<desc id="sivacor-flow-desc">If you can publish all the data, use SIVACOR as usual. If not, and you cannot share the data with the Data Editor, submit simulated data. If you can share them with the Data Editor but not upload them to SIVACOR, skip SIVACOR and share the data with us. If you can do both, use SIVACOR and share the data with us.</desc>
<defs><marker id="sivacor-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#263a52"/></marker></defs>
<rect x="1" y="10" width="280" height="70" rx="6" fill="#ffffff" stroke="#263a52" stroke-width="1.5"/>
<text x="15" y="35">Can you publish all the data</text>
<text x="15" y="54">in your replication package?</text>
<rect x="1" y="150" width="280" height="70" rx="6" fill="#ffffff" stroke="#263a52" stroke-width="1.5"/>
<text x="15" y="175">Can you share the confidential data</text>
<text x="15" y="194">with the Data Editor?</text>
<rect x="1" y="290" width="280" height="70" rx="6" fill="#ffffff" stroke="#263a52" stroke-width="1.5"/>
<text x="15" y="315">Are you allowed to upload the data</text>
<text x="15" y="334">to SIVACOR, a third-party system?</text>
<rect x="359" y="10" width="290" height="70" rx="6" fill="#e9ffee" stroke="#3c9a5f" stroke-width="1.5"/>
<text x="373" y="35" font-weight="700">Use SIVACOR</text>
<text x="373" y="54">No special steps are needed.</text>
<rect x="359" y="135" width="290" height="100" rx="6" fill="#fff8e1" stroke="#c9a227" stroke-width="1.5"/>
<text x="373" y="160" font-weight="700">Submit simulated data</text>
<text x="373" y="179">You can use SIVACOR to certify the</text>
<text x="373" y="198">package that runs on the simulated data</text>
<a href="{{ site.baseurl }}/synthetic-data/"><text x="373" y="217" text-decoration="underline">according to our guidelines.</text></a>
<rect x="359" y="280" width="290" height="90" rx="6" fill="#fff8e1" stroke="#c9a227" stroke-width="1.5"/>
<text x="373" y="305" font-weight="700">Do not use SIVACOR</text>
<text x="373" y="324">Share the data with us privately. We</text>
<text x="373" y="343">will run the package ourselves.</text>
<rect x="1" y="430" width="648" height="112" rx="6" fill="#e9ffee" stroke="#3c9a5f" stroke-width="1.5"/>
<text x="15" y="455" font-weight="700">Use SIVACOR, and share the data with us</text>
<text x="15" y="474">1. List the confidential files in .sivacorignore and turn on Keyed Hashing.</text>
<text x="15" y="493">2. Send us privately the same data files and the TRO HMAC Key file.</text>
<text x="15" y="512">We use them to verify that the checksums match the SIVACOR record.</text>
<path d="M281 45H357" fill="none" stroke="#263a52" stroke-width="1.5" marker-end="url(#sivacor-arrow)"/>
<text x="306" y="37" font-weight="700">Yes</text>
<path d="M281 185H357" fill="none" stroke="#263a52" stroke-width="1.5" marker-end="url(#sivacor-arrow)"/>
<text x="306" y="177" font-weight="700">No</text>
<path d="M281 325H357" fill="none" stroke="#263a52" stroke-width="1.5" marker-end="url(#sivacor-arrow)"/>
<text x="306" y="317" font-weight="700">No</text>
<path d="M141 80V148" fill="none" stroke="#263a52" stroke-width="1.5" marker-end="url(#sivacor-arrow)"/>
<text x="151" y="119" font-weight="700">No</text>
<path d="M141 220V288" fill="none" stroke="#263a52" stroke-width="1.5" marker-end="url(#sivacor-arrow)"/>
<text x="151" y="259" font-weight="700">Yes</text>
<path d="M141 360V428" fill="none" stroke="#263a52" stroke-width="1.5" marker-end="url(#sivacor-arrow)"/>
<text x="151" y="399" font-weight="700">Yes</text>
</svg>
</div>

Listing a file in `.sivacorignore` keeps it out of the certified package, but the file is still uploaded to SIVACOR's servers. Check that your data use agreement allows this. To arrange how to share the data with us, please contact the [Data Editor]({{ site.baseurl }}/editor/); do not upload confidential data to Zenodo.

# How to do it

1. **Finish the package first**, including the README, following [our instructions]({{ site.baseurl }}/package-howto/). You cannot change the package after it is certified, so remove extraneous files (such as `__MACOSX` and `.git` directories) now.
2. **Check that it can run unattended**: use relative paths, and make sure the code installs the packages it needs or that they are included. See [SIVACOR&#39;s preparation guide](https://docs.sivacor.org/docs/step0-prepare).
3. **Exclude confidential data**, if any and if the [chart above](#can-you-use-sivacor-with-confidential-data) allows you to use SIVACOR, by listing the files in a `.sivacorignore` file at the root of the package. They are available while the code runs and are removed from the certified package. Turn on "Keyed Hashing" when you submit, to protect the contents of the removed files, and share the key with the data editor. Explain in the README which files were removed and why. If you are concerned that intermediate datasets generated by the code, such as merged or cleaned datasets, could be used to reconstruct the confidential files, include them in .sivacorignore as well.
4. **Upload and run** the package at [submit.sivacor.org](https://submit.sivacor.org), logging in with your institution's account. Select the software, its version, and your main script.
5. **Compare the output with your paper.** If something differs, fix the package and run it again.
6. **Download the "Replicated Package" ZIP file right away.** SIVACOR deletes it after 14 days, or as soon as you start a new run. Submit it to Zenodo following [our instructions]({{ site.baseurl }}/zenodo/).

For a working example, see our [test package on GitHub](https://github.com/andreamoro-git/TestSivacor): a small Stata package with simulated data, one file of which is treated as confidential and excluded with `.sivacorignore`.

For help with a run, see the [SIVACOR documentation](https://docs.sivacor.org/) or write to [support@sivacor.org](mailto:support@sivacor.org).

# What to submit to us

Follow the usual [Zenodo instructions]({{ site.baseurl }}/zenodo/), with these differences:

- Upload the **"Replicated Package" ZIP exactly as you downloaded it**, in place of your own ZIP archive. Do not unpack, edit, or re-compress it: any change to the files breaks the match with the signed record.
- Upload the README as a separate file, as always. It must be identical to the one inside the ZIP.
- State in the README that the package was certified with SIVACOR.
- If you used Keyed Hashing, **do not upload the "TRO HMAC Key" file to Zenodo**. SIVACOR generates this file, but it is a separate download and is not included in the ZIP. Keep it in a safe place, and send it to us privately together with the confidential data: we cannot verify the checksums of the removed files without it.

If we ask for revisions that change the package, please run the revised version on SIVACOR again, so that the certified copy is the one we publish.

If you are unsure whether SIVACOR suits your package, please contact the [Data Editor]({{ site.baseurl }}/editor/).
