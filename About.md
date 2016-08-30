Due to practical reasons SELinux policy (type enforcement) does not adhere to any formal model that would ensure complete security of target system. This means that security issues can be present and their existence goes unseen unless someone manages to exploit them. Such issues can be caused by:
* Overly relaxed policy modules
* Unintended side effects of attribute/macro use
* Unforeseen module interactions

Encapsulation and interdependence of policy statements together with policy size make manual analysis difficult and extremely time consuming. This project aims at automation of policy analysis leading to simplification of proactive security approach.

***

## Use Cases
### Automated search for specified permission pathways (potential security issues)

Permission pathways (given combinations of permissions between multiple SELinux types) corresponding to potentially harmful actions in the system are found and reported to the user. Even very specific queries (focusing on given type) can be entered which can serve as (potentially more complex) "neverallow" rules.

### Regression testing
The tool makes it easy to compare query results between different policy versions. This feature ensures that recent changes (bug fixing, new policy modules, etc.) aren't decreasing security of the policy. Compared to "sediff", only relevant results are shown (potential security issues) and the process is more resource effective (especially memory usage).

### CVE evaluation (work in progress)
The tool could be used to evaluate feasibility of exploiting *common vulnerabilities and exposures* (CVE) on systems protected by SELinux. This could help pinpoint cases where SELinux can be used to prevent the attack and therefore expedite removal of the threat (temporary policy module can be shipped and applied significantly faster than new package version).

***

### Contact developers
For bugs or new query function ideas please create [github issue](https://github.com/vmojzis/sepolicy_analysis/issues). Simple patches can be sent by email or pull request. 
Questions are welcome on [my email](vmojzis@redhat.com)