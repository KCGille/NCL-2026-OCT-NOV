# NCL-2026-OCT-NOV
Reflection:

During the event, I faced many challenges and my weaknesses shined. Much of my military career has focused around doctrines and standards where deep research through military instructions and google is able to lead to the answer with persistence and time. While this is true for some of the NCL challenges I often came up short on my initial approach and wasted a lot of time researching the wrong information. I fell back to old habits rather than relying on the knowledge and resources that SANS has provided me through their training and resources.

Additionally, I approached a lot of the challenges thinking there would be a "tool" for everything or a public resource. When starting my curriculum in GPEN it is covered very early on how poorly that mindset will suit you. Many of the tools that SANS provides training over would (and does) apply to the challenges and would've benefited greatly utilizing those resources first just like I do my military instructions.

Nevertheless, I learned a lot during the event. I became more familiar with my personal VM suite and specifically the Linux operating system as a whole. I have never previously utilized Github in any setting and learned how to apply the tools hosted here in practice.

One of the challenges was a great reminder to use your EYES and that your initial response to an incident may often work but does not ALWAYS work and can cause a prolonged downtime depending on the incident. Not taking time to look for padding or traditional ciphertext patterns through comparisons when you have multiple ciphertexts from the same data stream should be the starting point before using external resources. Noticing that multiple ciphertexts share the same length while a known plaintext is shorter can quickly point you in the right direction. While using tools like dCode and CyberChef conversions helps keep momentum early (not even mentioning the bruteforce options). Pairing known plaintext with ciphertext via XOR turns a seemingly unrelated set of ciphertexts into a solvable comparison where it is very easy to find readable ASCII with CyberChef.
BLUF: use your eyes first, verify potential keys against every available ciphertext, and the readable ASCII can very quickly present itself.

Individual Report: cyberskyline.com/report/G1AG4375F41W

Team Report: cyberskyline.com/report/M2EFR469YGQB
