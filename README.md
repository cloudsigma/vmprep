# VMPrep — historical Linux image preparation

**Do not run the installer or guest scripts on current systems.** This project was written for 2013–2014 Linux releases. The original installer link is no longer available. The scripts make privileged changes and assume a specific disk and network layout.

## What to use instead

- For an existing CloudSigma server image, check the [Library drive](https://docs.cloudsigma.com/en/latest/libdrives.html) installation notes, default login account, architecture and firmware before cloning it.
- For first boot, use an image with the maintained [CloudSigma cloud-init datasource](https://docs.cloud-init.io/en/latest/reference/datasources/cloudsigma.html), serial support and the correct guest configuration. Attach [public keys](https://docs.cloudsigma.com/en/latest/keypairs.html#attaching-pubkeys-to-a-server) through the platform. Provide cloud-config through [cloudinit-user-data](https://docs.cloudsigma.com/en/latest/meta.html#server-s-metadata-fields-with-special-meaning).
- For custom images, follow your distribution’s supported build and generalisation process. Verify storage growth, clean machine identity, distinct SSH host keys on independent clones, networking and reboot behaviour. Cloud-init handles guest initialisation, not the entire image build.

There is no drop-in migration from VMPrep. Review any use of `hostname` or `run_on_first_boot` metadata, SSH key installation, the default user and initial login policy before switching images. Do not assume the old console-password behaviour or a privileged command hook is present.

[Original source, compatibility table and installation notes](https://github.com/cloudsigma/vmprep/tree/18c447b8bcb143408bb5f9b5bd746e05d6693191) are preserved for historical reference only.
