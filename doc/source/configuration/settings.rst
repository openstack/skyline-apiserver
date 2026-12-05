.. _configuration-settings:

==================
Settings Reference
==================

Skyline APIServer use ``tox -e genconfig`` to generate a sample configuration
file ``skyline.yaml.sample`` in ``etc`` directory.

.. code-block:: yaml

    default:
      access_token_expire: 3600
      access_token_renew: 1800
      cafile: ''
      cors_allow_origins: []
      database_url: sqlite:////tmp/skyline.db
      debug: false
      log_dir: /var/log/skyline
      log_file: skyline.log
      policy_file_path: /etc/skyline/policy
      policy_file_suffix: policy.yaml
      prometheus_basic_auth_password: ''
      prometheus_basic_auth_user: ''
      prometheus_enable_basic_auth: false
      prometheus_endpoint: http://localhost:9091
      secret_key: aCtmgbcUqYUy_HNVg5BDXCaeJgJQzHJXwqbXr0Nmb2o
      session_name: session
      ssl_enabled: true
    openstack:
      base_domains:
      - heat_user_domain
      default_region: RegionOne
      user_default_domain: Default
      enforce_new_defaults: true
      extension_mapping:
        floating-ip-port-forwarding: neutron_port_forwarding
        fwaas_v2: neutron_firewall
        qos: neutron_qos
        vpnaas: neutron_vpn
      interface_type: public
      keystone_url: http://127.0.0.1:5000/v3/
      nginx_prefix: /api/openstack
      reclaim_instance_interval: 604800
      service_mapping:
        baremetal: ironic
        block-storage: cinder
        compute: nova
        container: zun
        container-infra: magnum
        database: trove
        dns: designate
        identity: keystone
        image: glance
        instance-ha: masakari
        key-manager: barbican
        load-balancer: octavia
        messaging: zaqar
        network: neutron
        object-store: swift
        orchestration: heat
        placement: placement
        rating: cloudkitty
        sharev2: manilav2
      sso_enabled: false
      sso_identity_providers: []
      sso_protocols:
      - openid
      sso_region: RegionOne
      system_admin_roles:
      - admin
      - system_admin
      system_project: service
      system_project_domain: Default
      system_reader_roles:
      - system_reader
      system_user_domain: Default
      system_user_name: skyline
      system_user_password: ''
    setting:
      base_settings:
      - flavor_families
      - gpu_models
      - usb_models
      flavor_families:
      - architecture: x86_architecture
        categories:
        - name: general_purpose
          properties: []
        - name: compute_optimized
          properties: []
        - name: memory_optimized
          properties: []
        - name: high_clock_speed
          properties: []
      - architecture: heterogeneous_computing
        categories:
        - name: compute_optimized_type_with_gpu
          properties: []
        - name: visualization_compute_optimized_type_with_gpu
          properties: []
      gpu_models:
      - nvidia_t4
      usb_models:
      - usb_c

SSO identity providers
----------------------

When ``sso_enabled`` is ``true``, Skyline can expose one or more SSO login
options via the ``/sso`` endpoint.

* ``sso_protocols``: used only when ``sso_identity_providers`` is empty.
  Skyline returns one generic option per protocol, pointing at Keystone's
  protocol-level WebSSO endpoint
  (``/v3/auth/OS-FEDERATION/websso/{protocol}``).
* ``sso_identity_providers``: when set, Skyline returns one option per
  identity provider, pointing at the IdP-specific WebSSO endpoint
  (``/v3/auth/OS-FEDERATION/identity_providers/{name}/protocols/{protocol}/websso``).
  In this case ``sso_protocols`` is ignored.

Each identity provider entry requires:

* ``name``: Keystone identity provider ID
* ``protocol``: federation protocol, for example ``openid``
* ``label``: display name shown in the login UI

Example:

.. code-block:: yaml

    openstack:
      sso_enabled: true
      sso_identity_providers:
      - name: keycloak
        protocol: openid
        label: KeyCloak SSO
      - name: adfs
        protocol: openid
        label: Corporate ADFS

Configuration snippets
----------------------

Besides ``skyline.yaml``, Skyline reads every ``*.yaml`` file in the
``skyline.yaml.d`` directory next to it, for example
``/etc/skyline/skyline.yaml.d``. The directory is optional. The files are
merged over ``skyline.yaml`` in name order, so a later file wins over an
earlier one. Mappings are merged key by key, so a snippet only needs the
options it changes; any other value, a list included, replaces the one before
it. Empty files are skipped, and a file that is not a mapping is an error.

A group whose value is null does not change that group. YAML produces null
when the group is present and every option under it is commented out:

.. code-block:: yaml

    default:
      # database_url: mysql://skyline:password@127.0.0.1:3306/skyline

Skyline reads that group as an empty mapping. Options already set for the
group in ``skyline.yaml`` or an earlier snippet stay as they are. The null
value does not remove the group or any of its options.

This lets a deployment keep secrets apart from the rest of the configuration.
For example, ``/etc/skyline/skyline.yaml.d/10-database.yaml`` can hold only
the database URL:

.. code-block:: yaml

    default:
      database_url: mysql://skyline:password@127.0.0.1:3306/skyline
