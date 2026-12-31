Pkl CloudFormation Extras
------------------

> Convenient abstractions over [cloudformation-pkl](https://github.com/aws-cloudformation/cloudformation-pkl)

[Check out the PklDoc](https://jamesward.github.io/cfn-pkl-extras/pkg.pkl-lang.org/github.com/jamesward/cfn-pkl-extras/cfn-pkl-extras/current/index.html)

## Usage

Add the dependency to a `PklProject` file:
```pkl
amends "pkl:Project"

dependencies {
  ["cfn-pkl-extras"] {
    uri = "package://pkg.pkl-lang.org/github.com/jamesward/cfn-pkl-extras/cfn-pkl-extras@0.2.11"
  }
}
```

## High-Level Template for Domains & DNS

> Register, transfer, and manage domains including DNS records and web redirects

[PklDoc](https://jamesward.github.io/cfn-pkl-extras/pkg.pkl-lang.org/github.com/jamesward/cfn-pkl-extras/cfn-pkl-extras/current/template/)

```pkl
amends "@cfn-pkl-extras/template.pkl"

contact {
  firstName = "Joe"
  lastName = "Bob"
  type = "PERSON"
  addressLine1 = "PO Box 123"
  city = "Anywhere"
  state = "CA"
  countryCode = "US"
  zipCode = "93444"
  phoneNumber = "+1.3035551212"
  email = "joe@bob.com"
}

registeredDomains {
  ["foo.com"] {
    records {
      new {
        type = "A"
        values {
          "192.168.0.1"
        }
      }
      new {
        sub = "www"
        type = "CNAME"
        values {
          "asite.com"
        }
      }
    }
  }

  ["bar.com"] {
    redirect {
      to = "https://coolsite.com"
      aliases {
        "www.bar.com"
      }
    }
  }
}

externalDomains {
  ["foo.dev"] {
    records {
      new {
        sub = "www"
        type = "CNAME"
        values {
          "foo.herokudns.com"
        }
      }
    }
    redirect {
      to = "https://www.foo.dev"
      preservePath = true
    }
  }
}
```

### Multiple Independent Redirects

`redirect` remains available for backwards compatibility. Use `redirects` to add independent hostname redirects under the same apex domain; each entry receives its own ACM certificate, CloudFront function, distribution, and DNS records.

```pkl
registeredDomains {
  ["example.com"] {
    redirect {
      to = "https://www.example.net"
      aliases { "www.example.com" }
    }
    redirects {
      new patterns.BasicRedirect {
        sub = "mcp"
        to = "https://mcp.example.net/server"
        // Subdomain redirects automatically use a CNAME, preserving an
        // existing CNAME logical resource during migration.
        preserveQuery = true
        preserveMethods = true
        pathMappings {
          new patterns.RedirectPathMapping {
            paths {
              "/.well-known/oauth-protected-resource"
              "/.well-known/oauth-protected-resource/"
            }
            to = "https://mcp.example.net/.well-known/oauth-protected-resource/server"
          }
        }
      }
    }
  }
}
```

POST uses 307/308 as before. Set `preserveMethods = true` to use 307/308 for every non-GET/HEAD method, preserving request methods and bodies.

### Proxying Instead of Redirecting

Some clients (for example AI agents) refuse to follow a redirect to a different origin. Set `proxy = true` to have CloudFront fetch `to` and serve its content directly from your hostname, with no redirect. `to` must be an `https://` URL; only GET and HEAD are allowed, and `pathMappings`/`preserveMethods` are not supported. With `preservePath = true` the request path is appended to `to`'s path. Logical resource IDs match a plain redirect, so an existing redirect switches to a proxy in place.

```pkl
redirects {
  new patterns.BasicRedirect {
    sub = "start"
    to = "https://raw.githubusercontent.com/org/repo/refs/heads/main/README.md"
    proxy = true
  }
}
```

### Reverse Proxies

`proxies` puts a host name in front of another server, for example a home server behind dynamic DNS. CloudFront forwards every request (any method, path, query string, header and cookie) to `origin` without caching and returns the origin's response unchanged. HTTP requests to the proxy are redirected to HTTPS; nothing else is redirected. `origin` is a scheme, host and optional port (80, 443 or 1024-65535). The scheme sets how CloudFront connects to the origin, and an `https` origin needs a publicly trusted certificate. The viewer's Host header is forwarded by default; set `forwardHostHeader = false` when an `https` origin's certificate only covers its own host name.

```pkl
["example.com"] {
  proxies {
    new patterns.ReverseProxy {
      sub = "home"
      origin = "http://myhome.example.net:8080"
    }
  }
}
```

### Static Site Path Proxies

A `staticSite` can send some paths to another server while S3 serves the rest. Each `proxies` entry adds a CloudFront cache behavior for `pathPattern` (`*` matches any characters, including `/`) that forwards every request (any method, the original path, query string, headers and cookies) to `origin` without caching. Entries take precedence in order. The site's viewer-request function (path redirects, `redirectHosts` and the directory-index rewrite) does not run for proxied paths. `origin` follows the same rules as a reverse proxy, but the viewer's Host header is not forwarded by default, because origins such as Heroku route by their own host name; set `forwardHostHeader = true` to forward it.

```pkl
staticSite {
  githubRepo = "org/site"
  proxies {
    new patterns.PathProxy {
      pathPattern = "/app*"
      origin = "https://app.example.com"
    }
  }
}
```

### Bounding the Roles It Makes

When the stack is deployed with a role that may make IAM roles only with a permissions boundary (see "Git Sync" below), name that boundary, a customer-managed policy in the stack's account, and every role the template makes gets it:

```pkl
amends "@cfn-pkl-extras/template.pkl"

roleBoundaryPolicy = "domains-boundary"
```

### Private Buckets

`storage.privateBucket` is a bucket only its account reaches: public access blocked, ACLs off, SSE-S3, and kept when its stack goes.

```pkl
import "@cfn-pkl-extras/storage.pkl"

Resources {
  ["Recordings"] = (new s3bucket.Bucket {
    LifecycleConfiguration { /* ... */ }
  }) |> storage.privateBucket
}
```

## Lower-Level Abstractions

### Custom Resources

> Create CloudFormation Custom Resources backed by the published [cfn-extras-resource](https://github.com/jamesward/cfn-extras-resource) Lambda artifact

[CustomResource PklDoc](https://jamesward.github.io/cfn-pkl-extras/pkg.pkl-lang.org/github.com/jamesward/cfn-pkl-extras/cfn-pkl-extras/current/customResources/CustomResource.html)

Every custom resource uses the same public, versioned artifact from cfn-extras-resource (Lambda self-managed S3 storage, so there's nothing to build or upload). Each resource just picks its `handler`. The available handlers are listed in the [cfn-extras-resource README](https://github.com/jamesward/cfn-extras-resource#resources); for example `cfn_extras.domain.handler`, `cfn_extras.connection_lookup.handler`, `cfn_extras.hosted_zone.handler`, `cfn_extras.sdk_call.handler`, `cfn_extras.trigger_build.handler` and `cfn_extras.cleanup_bucket.handler`.

Example: the Domain resource. `route53.Domain` (below) wraps this for you.
```pkl
import "@cfn-pkl-extras/customResources.pkl"

local domainCustomResource = new customResources.CustomResource {
  resourceName = "Domain"
  handler = "cfn_extras.domain.handler"
  timeout = 600.s
  managedPolicyArns {
    "arn:aws:iam::aws:policy/AmazonRoute53DomainsFullAccess"
  }
}

// The Lambda and IAM role, then one CustomResource per instance
domainResources = domainCustomResource.resources
aDomain = domainCustomResource.instance(new Mapping {
  ["DomainName"] = "foo.com"
  ["AutoRenew"] = true
})
```

Example: call one AWS SDK method, like CDK's `AwsCustomResource`.
```pkl
import "@cfn-pkl-extras/customResources.pkl"

local sdkCall = customResources.sdkCall(new Listing {
  new customResources.Allow {
    actions { "ssm:GetParameter" }
    resource { "*" }
  }
})

sdkResources = sdkCall.resources
parameter = sdkCall.instance(new Mapping {
  ["Service"] = "ssm"
  ["Action"] = "get_parameter"
  ["Parameters"] = new Mapping { ["Name"] = "/my/parameter" }
})
```

### Hosted Zones & Domain Records

[route53 PklDoc](https://jamesward.github.io/cfn-pkl-extras/pkg.pkl-lang.org/github.com/jamesward/cfn-pkl-extras/cfn-pkl-extras/current/route53/index.html)

```pkl
amends "@cfn/template.pkl"
import "@cfn-pkl-extras/route53.pkl"

Resources {
  // Setup the required CustomResources
  ...route53.hostedZoneCustomResource.resources

  ...route53.hostedZone(new route53.DomainName {
    name = "foo.com"
  })

  ...route53.domainRecords("foo.com", new Listing<route53.DomainRecord> {
    new {
      sub = "www"
      type = "CNAME"
      values {
        "asdf.com"
      }
    }
  })
}
```

### Domains

> Register & transfer domain names

[route53 PklDoc](https://jamesward.github.io/cfn-pkl-extras/pkg.pkl-lang.org/github.com/jamesward/cfn-pkl-extras/cfn-pkl-extras/current/route53/index.html)

```pkl
amends "@cfn/template.pkl"
import "@cfn-pkl-extras/route53.pkl"

Resources {
  // Setup the required CustomResources
  ...route53.domainCustomResource.resources

  ...new route53.Domain {
    domainName = new route53.DomainName { name = "foo.com" }
    contact {
      // your contact details
    }
  }.resources
}
```

### Git Sync

> What deploys a stack with CloudFormation Git sync, from a stack of its own

[gitsync PklDoc](https://jamesward.github.io/cfn-pkl-extras/pkg.pkl-lang.org/github.com/jamesward/cfn-pkl-extras/cfn-pkl-extras/current/gitsync/index.html)

A stack that Git sync deploys runs as a role, so whatever can push to the repository can do what that role allows. Keep the repository link, the sync configuration and the roles in a separate stack that's deployed by hand, and a push can't widen them. Every resource here is retained, so it can also be imported when Git sync was first set up in the console.

```pkl
amends "@cfn/template.pkl"

import "@cfn/cloudformation.pkl"
import "@cfn/aws/iam/role.pkl" as iamrole
import "@cfn-pkl-extras/gitsync.pkl"

Parameters {
  ["JameswardConnection"] { Type = "String" }  // gitsync.connectionOf("jamesward")
}

Resources {
  ["ExampleLink"] = gitsync.link("jamesward", "example")
  ["ExampleSync"] = gitsync.sync("example", "infra/deploy.yaml", "ExampleSyncRole", "FILE_CHANGE")
  ["ExampleSyncRole"] = gitsync.syncRole("example-sync", "example", cloudformation.Ref("JameswardConnection"))
  // The stack's own role (its service role): what its template makes, and roles only with a boundary.
  ["ExampleDeployRole"] = new iamrole.Role {
    RoleName = "example-deploy"
    AssumeRolePolicyDocument { /* cloudformation.amazonaws.com */ }
    Policies {
      new {
        PolicyName = "deploy"
        PolicyDocument {
          Version = "2012-10-17"
          Statement {
            ...gitsync.boundedRoles(
              cloudformation.Sub("arn:${AWS::Partition}:iam::${AWS::AccountId}:role/example-*"),
              cloudformation.Ref("ExampleBoundary"),
              new Listing { "lambda.amazonaws.com" }
            )
          }
        }
      }
    }
  } |> gitsync.kept
}
```

`gitsync.deployRole`, `gitsync.boundary`, `gitsync.bucketStatement`, `gitsync.functionStatement` and `gitsync.connectionStatement` are the other shapes such a stack needs. For a stack made with `template.pkl`, `templatePermissions.deploy(stack, boundary)` is its role's statements and `templatePermissions.roleBoundary(stack)` its roles' boundary:

```pkl
["DomainsBoundary"] = gitsync.boundary("domains-boundary", "The most that a role of the domains stack can do", templatePermissions.roleBoundary("domains"))
["DomainsDeployRole"] = gitsync.deployRole("domains-deploy", "domains", templatePermissions.deploy("domains", cloudformation.Ref("DomainsBoundary")))
```

`gitsync.boundedUsers` does the same for IAM users the stack makes, without their access keys. The stack's role is set when the stack is created (`--role-arn`), or later with `update-stack --use-previous-template --role-arn`; Git sync keeps using it.
