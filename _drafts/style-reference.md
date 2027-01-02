---
# ---------------------------------------------------------------------------
# TEMPLATE + STYLE REFERENCE. This lives in _drafts/, so it is never published.
# To start a real post, copy this file to
#   _posts/YYYY-MM-DD-short-slug.md
# fill in the front matter, and replace the body. The slug becomes the URL:
#   /blog/short-slug/
# ---------------------------------------------------------------------------
title: "Style reference: everything a post can do"
description: One sentence that shows under the title and in the post list, link previews and RSS.

# Optional. Fills the "reading card" under the title. Delete any line you don't need.
source:
  title: "FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness"
  url: https://arxiv.org/abs/2205.14135
  authors: Dao et al., 2022
takeaway: The one idea a reader should leave with. **Markdown** works here.
prereqs: [softmax, GPU memory hierarchy, CUDA basics]

tags: [gpu, attention, paper-notes]
math: true          # loads KaTeX on this page only; leave out if there is no math
---

This is the opening paragraph. Keep it to what you read, why it's worth the
reader's time, and what they'll understand by the end.

* TOC
{:toc}

## Headings and text

Use `##` for sections and `###` for subsections; the `#` title comes from the
front matter. Text can be **bold**, *italic*, `inline code`, or a
[link](https://loganchu.github.io). Footnotes work too.[^1]

> A blockquote, for quoting the paper directly.

- Bulleted lists
- for short, parallel points

1. Numbered lists
2. for steps in order

## Code

Fence code with the language name for highlighting:

```cuda
__global__ void scale(float* x, float a, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n) x[i] *= a;   // one thread per element
}
```

```python
import torch

q, k, v = (torch.randn(1, 8, 1024, 64, device="cuda") for _ in range(3))
out = torch.nn.functional.scaled_dot_product_attention(q, k, v)
```

## Math

Wrap math in **double** dollar signs. Inline: $$O(N^2)$$ memory for an
$$N \times N$$ score matrix. On its own line, it becomes a display equation:

$$
\mathrm{Attention}(Q, K, V) = \mathrm{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}\right) V
$$

(Single dollar signs are not math. Markdown would read the underscores inside
them as italics.)

## Tables

| Kernel        | Time (ms) | Memory (GB) |
|---------------|----------:|------------:|
| Naive         |     12.4  |        4.0  |
| Fused         |      3.1  |        0.6  |

## Images

Put images in `images/blog/<slug>/` and reference them with an absolute path.
A line in italics right under an image becomes its caption:

![The GPU memory hierarchy](/images/compute.jpg)
*Caption: what the figure shows, and where it's from.*

---

[^1]: Footnotes collect at the bottom of the post, with a link back.
