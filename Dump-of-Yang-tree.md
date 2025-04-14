
{
  "server_capabilities": {
    "supported_models": [
      {
        "name": "openconfig-acl",
        "organization": "OpenConfig working group",
        "version": "1.0.2"
      },
      {
        "name": "openconfig-interfaces",
        "organization": "OpenConfig working group",
        "version": ""
      },
      {
        "name": "openconfig-acl",
        "organization": "OpenConfig working group",
        "version": ""
      },
      {
        "name": "openconfig-sampling-sflow",
        "organization": "OpenConfig working group",
        "version": ""
      },
      {
        "name": "openconfig-lldp",
        "organization": "OpenConfig working group",
        "version": "1.0.2"
      },
      {
        "name": "openconfig-platform",
        "organization": "OpenConfig working group",
        "version": "1.0.2"
      },
      {
        "name": "openconfig-system",
        "organization": "OpenConfig working group",
        "version": "1.0.2"
      },
      {
        "name": "ietf-yang-library",
        "organization": "IETF NETCONF (Network Configuration) Working Group",
        "version": "2016-06-21"
      },
      {
        "name": "sonic-db",
        "organization": "SONiC",
        "version": "0.1.0"
      }
    ],
    "supported_encodings": [
      "json",
      "json_ietf",
      "proto"
    ],
    "gnmi_version": "0.7.0"
  },
  "queries": [
    {
      "path": "/acl",
      "result": {}
    },
    {
      "path": "/interfaces",
      "result": {
        "openconfig-interfaces:interfaces": {
          "interface": [
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet0"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet0",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet0"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.0",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.0",
                            "state": {
                              "ip": "10.0.0.0",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet4"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet4",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet4"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.2",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.2",
                            "state": {
                              "ip": "10.0.0.2",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet8"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet8",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet8"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.4",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.4",
                            "state": {
                              "ip": "10.0.0.4",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet12"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet12",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet12"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.6",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.6",
                            "state": {
                              "ip": "10.0.0.6",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet16"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet16",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet16"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.8",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.8",
                            "state": {
                              "ip": "10.0.0.8",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet20"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet20",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet20"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.10",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.10",
                            "state": {
                              "ip": "10.0.0.10",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet24"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet24",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet24"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.12",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.12",
                            "state": {
                              "ip": "10.0.0.12",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet28"
              },
              "openconfig-if-ethernet:ethernet": {
 "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet28",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet28"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.14",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.14",
                            "state": {
                              "ip": "10.0.0.14",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet32"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet32",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet32"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.16",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.16",
                            "state": {
                              "ip": "10.0.0.16",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet36"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet36",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet36"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.18",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.18",
                            "state": {
                              "ip": "10.0.0.18",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet40"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet40",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet40"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.20",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.20",
                            "state": {
                              "ip": "10.0.0.20",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet44"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet44",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet44"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.22",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.22",
                            "state": {
                              "ip": "10.0.0.22",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet48"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet48",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet48"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.24",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.24",
                            "state": {
                              "ip": "10.0.0.24",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet52"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet52",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet52"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.26",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.26",
                            "state": {
                              "ip": "10.0.0.26",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet56"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet56",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet56"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.28",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.28",
                            "state": {
                              "ip": "10.0.0.28",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet60"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet60",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
"mtu": 9100,
                "name": "Ethernet60"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.30",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.30",
                            "state": {
                              "ip": "10.0.0.30",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet64"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet64",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet64"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.32",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.32",
                            "state": {
                              "ip": "10.0.0.32",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet68"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet68",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet68"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.34",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.34",
                            "state": {
                              "ip": "10.0.0.34",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet72"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet72",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet72"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.36",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.36",
                            "state": {
                              "ip": "10.0.0.36",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet76"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet76",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet76"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.38",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.38",
                            "state": {
                              "ip": "10.0.0.38",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet80"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet80",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet80"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.40",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.40",
                            "state": {
                              "ip": "10.0.0.40",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet84"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet84",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet84"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.42",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.42",
                            "state": {
                              "ip": "10.0.0.42",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet88"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet88",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet88"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.44",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.44",
                            "state": {
                              "ip": "10.0.0.44",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet92"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet92",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet92"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.46",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.46",
                            "state": {
                              "ip": "10.0.0.46",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet96"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet96",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet96"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.48",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.48",
                            "state": {
                              "ip": "10.0.0.48",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet100"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet100",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet100"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.50",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.50",
                            "state": {
                              "ip": "10.0.0.50",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet104"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet104",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet104"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.52",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.52",
                            "state": {
                              "ip": "10.0.0.52",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet108"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet108",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet108"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.54",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.54",
                            "state": {
                              "ip": "10.0.0.54",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet112"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet112",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet112"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.56",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.56",
                            "state": {
                              "ip": "10.0.0.56",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet116"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet116",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet116"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.58",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.58",
                            "state": {
                              "ip": "10.0.0.58",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet120"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet120",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet120"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.60",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.60",
                            "state": {
                              "ip": "10.0.0.60",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            },
            {
              "config": {
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet124"
              },
              "openconfig-if-ethernet:ethernet": {
                "config": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                },
                "state": {
                  "port-speed": "openconfig-if-ethernet:SPEED_40GB"
                }
              },
              "name": "Ethernet124",
              "state": {
                "admin-status": "UP",
                "description": "",
                "enabled": true,
                "mtu": 9100,
                "name": "Ethernet124"
              },
              "subinterfaces": {
                "subinterface": [
                  {
                    "config": {
                      "index": 0
                    },
                    "index": 0,
                    "openconfig-if-ip:ipv4": {
                      "addresses": {
                        "address": [
                          {
                            "config": {
                              "ip": "10.0.0.62",
                              "prefix-length": 31
                            },
                            "ip": "10.0.0.62",
                            "state": {
                              "ip": "10.0.0.62",
                              "prefix-length": 31
                            }
                          }
                        ]
                      }
                    },
                    "openconfig-if-ip:ipv6": {
                      "config": {
                        "enabled": false
                      },
                      "state": {
                        "enabled": false
                      }
                    },
                    "state": {
                      "index": 0
                    }
                  }
                ]
              }
            }
          ]
        }
      }
    },
    {
      "path": "/acl",
      "result": {}
    },
    {
      "path": "/sampling/sflow",
      "result": {
        "openconfig-sampling-sflow:sflow": {
          "config": {
            "enabled": false
          },
          "state": {
            "enabled": false
          }
        }
      }
    },
    {
      "path": "/lldp",
      "result": {}
    },
    {
      "path": "/components",
      "result": {
        "openconfig-platform:components": {
          "component": [
            {
              "name": "System Eeprom",
              "state": {
                "empty": false,
                "location": "Slot 1",
                "name": "System Eeprom",
                "oper-status": "openconfig-platform-types:ACTIVE",
                "removable": false
              }
            }
          ]
        }
      }
    },
    {
      "path": "/system",
      "error": "GRPC ERROR Host: 127.0.0.1:8080, Error: Not implemented processGet, path: "
    },
    {
      "path": "/sonic-db",
      "error": "GRPC ERROR Host: 127.0.0.1:8080, Error: Node sonic-db not found in the given gnmi path elem:{name:\"sonic-db\"}: "
    }
  ]
yang_tree.json
Displaying yang_tree.json.