> The entities, their keys, and the relationships the rest of the system builds on.
> **Status: current.** Source of truth: `apps/backend/src/infrastructure/database/contract.prisma`.

The model replaces the legacy Django schema: one row per real-world thing, enums instead of
polymorphic flags, and explicit join tables (Prisma 8 has no implicit many-to-many). Most of these
tables have **no API yet** — see [Planned endpoints](Planned-endpoints).

## Relationships

```mermaid
erDiagram
  User ||--o{ Session : has
  User ||--o{ Enrollment : holds
  ClassRecord ||--o{ Enrollment : contains

  Faculty ||--o{ FacultyCourse : offers
  Course ||--o{ FacultyCourse : offered_in
  Course ||--o{ CourseUnit : offers
  CourseUnit ||--o{ Occurrence : occurs_as
  Course ||--o{ Occurrence : runs
  Occurrence ||--o{ ClassRecord : has
  Occurrence ||--o{ ExchangePeriod : opens
  ClassRecord ||--o{ SlotClass : scheduled
  ScheduleSlot ||--o{ SlotClass : assigned
  ScheduleSlot ||--o{ SlotProfessor : taught_by
  Professor ||--o{ SlotProfessor : teaches

  User ||--o{ ExchangeRequest : creates
  ExchangeRequest ||--o{ ExchangeItem : contains
  User ||--o{ ExchangeItem : moves
  Occurrence ||--o{ ExchangeItem : about

  User ||--o{ EnrollmentRequest : submits
  EnrollmentRequest ||--o{ EnrollmentRequestOption : has
  Occurrence ||--o{ EnrollmentRequestOption : option

  User ||--o{ PlannerState : saves
  User ||--o{ AdminCourse : scoped
  Course ||--o{ AdminCourse : scope
  User ||--o{ AdminOccurrence : scoped
  Occurrence ||--o{ AdminOccurrence : scope
  User ||--o{ StudentCourseMetadata : has
  Course ||--o{ StudentCourseMetadata : metadata
```

> see interactive uml here: [![Database ERD](docs/erd.svg)](https://erddocs.com/#sql=v1.H4sIAAAAAAAAE81c3XIbN7K-11N08cbkCTm0ld1sSq6sI0u0V4n-VqI2J5VKidAMSCIaArMARjTX66q92gfYOs9wHmyf5FR3A_NDUrKcI9dGFzY5nMEAjUb_fP0BwyGUTkJhlVuIwdc7O8MhjMeX8Fqkt1Jn8O9__A9kwosb4SSkRnsrUr8zHOJ9h9KpmQZb5nIPjJZgzRIKacFKkQ-WxuYZ-LnSsz5oA1lZ5CoVXmbgvFV65ujyNBczh635ufCQCg2ZcmJmpYSl8nOQIp2D8XNpExjdSbuCXM5EuoLC5KuFscVcpXBjhU7n2Ep3Jv3oXToXeibHq0L2Qbnr1JTWyWv5rlBWeGV0H0SaysLL7ItU6FTmMoMbY3IptOuBov5YWeQixR9WIMApPcslSF0uIDV5udBJkMI3T_eHzV2qmbBWkNBhYTKZQ3ehrDWWu-LnEtxKp_CLuek9_fuxRYADEhjQ37__-S_o4FszibPS2YPj0dFBH06O6L8kSaA1-V0XRqCyPre29idSkcmFSmElhe0lccTPHHR4okBlHRC5lSJbAU-lA5Fa49zWBrEd1wdnYMIdT1Q2AeVIVlGeVdMgcqNlsjbWK618Y6yuvPlFpr6zB68P-3BwdnIeRgrixtEa6NNrB2KmjfMqTbb2LL5cviuMkw713Xlxk1M_psbi8nAgtVd-BUZTh68ujrcPs5r5ufKOFqbROSvEf5k0La2VOpX_hU13i7trkxq6osS1ynpbW1QO7pRT2B9szhlq7Px7_EHgu_xcepWCk1aJPIGTMveqyOXWxljADroymSWkI_AFK0mPlrWbCytJUxoSt2ZZz8RZNYhqJpSLU9FnWaHQ-6A0f-N3dva2duj1IQjPHdl9vvv74e5X_XCNelVfTJLts8eCaCrRZF2uk0p9wcoSh-_n28XjxEJCPU2kiKTS7fXAelxPw33NpWZRGKe8hK7KWBd7IHRGj2rhSytyuJWrrQ9302oGjsLD_SDLo6wHVqLAXW2xQWknrd-ulmilla5NJKmoLfV2mR7kwqGYhmgrlMnwk8gWSsMQZLDboLxcOBB5DvgdzHS6ta1aX9CT-IZefQ7b_Bls_YsEjg5Hp-Oj8Y9P3lt2HVdOWni_A6huaI_I8cK3KoPhEE5PRgd9oOXa2X2---XzF7tf_q6zA_RbmedkqL6AUqu_lnIPzo4OD0DkS7FyUFhzpzLpQHmyY-jx0aeaUnvXh5vSg-CGnC8zqT1YOZU0VxmQtmTKytTXc74QK9DyTlqYizsJuZnN6NYExnPJTVX3TnOzhEXpPDiv8hxuJFBfvYHUSlRYP5fKosnJzJI8U_fcOD-z0nFTHm9zcHp1fOxAOIw5vNKpx77xeEHpTL6TrpfsAMiFUHmQ3iv4lu_YAdC4qMP1HW75bW5uWBbSOfAK4xa8IfUwV9IKm85Xe3B5dT66uLocXcAfYf_w5OgU_gj4NYF9vTI6DJgCIP7ZWBA35o7lZArJvoJXTiG0zF822hRZpjDMEXm-4pbmJs8cZNJ5W6Ze3UkYgpO-LECkeKeDbiZz6SVGg7YPmTUFRKfZB-nThASBAUpqCpnFAXaXGLb5uVxRz0TqS3wrfgCje5CrO9QSzc_uY39DcBG-1YsY27cmp7AD9fYCP3-byakoc9_FgfVQxjzD2b6HQ-HlWC0aN2mz7PboLqmtyfOF1N5FczGqLv30M94RtMkdcIN4R7h0If9aSud_-hkAvrUyp5ix24k_0wPGdnrNVsbCziQ188hW-IFWI0dk97izjUvc3ar3oV3XGFD1qh0AJ52jGa3_LvkS_SzqKYi3NGalvqWeFxdvqS_RbawcJ9ILilXZvtBiP2j9QjcXudBa2ksvfHzveePSTz_vfCALe1YIXHxW6MwswJtbqcleaJh7X5xhwJMac6tkAgdz46QGgzbjux_G6DersQsrOYa_MymZBnSNB5cXb9ByeUk6X4WY8p1CcYb4a2qN9lJnSTChQXhkRdGezcXu778CM6WbuS_cT7JUYMUydtsFg1ZI65TzMtsDAYevIZfilhvr3oj0tiz6lGyoVPTR7rke2zZ0aSsl8wxKR2MIowsvdQkcG3NbFmGFCzfn8CN26k7kpXzJnSGJwFzN5gOpvTXFCsUlYCqcp0fBldOpSqXDVUiP_AmvBocB6DJ2gIzDUcOThEs8n1fxU63sU-y-24Of-MGf-7UbwKsKrxh9SJZnDw6Ew1Co97hFjsumUFa6xk248r_9lix3N76z17xWPfJzLyjcUzrd4RB2E7g6PfrL6OLyaPwjHOyP94_P3lJ0XSVxU2sWVdTIyWXI5z5TEPBGpGXuV6TBGHPq1aI1sag-nTejq_NO5dLiBL8KXm30DvVTefjFKL1XeQYK7G8kRmgy5KcOVV7kMKWXqiohONk_hyE3dn5xdjh6zQlBBjfSL6XU9QMcx4pwYcWNO1gIvYpJRnBF54RawNeowZhbqUXo5WJ3kVQW6ljpWxeFUJm5D1E6wR3VQRL9HWnPH4J8NtPIbjQfmPS2c9qGnOugC4V8nIyODppSbq4kbhpBi9YjHfg7dE7oX5ogfEOjk8Nh--UhoMPkJvjrds8LMaMcM4FTA2zPPbwZcUKhOVITGQV2XTQmJ-IXzFNXRYhJMpnmwlLk1-vDrSx8SGQlWLm0mJGgtudK3-IQ2u8l1fcxnitUeistJ5u5upX5Cq1JQr7iurQ5_jIzWu7B36Q1iD65ciEtzT7-3BbgY61GWWThJi8XhbEiT6pLXYodguJt1xtoJHGumYPUrvM-v1pqVUcjdbLy088ts4WTWFmnat0tdhfVSonrmXwaAx4fWQotO9BQ-DDSo6zWwrjqoHrNFnNePbdu0YPa32vWQ45Jqlt9hwbitOVl8aHHeg8WZtate1knt21v0LjK4t4P4E7sGM4YdFtAT4_dPF7LV7HhgeOgeCpSzpK7Kee5fXDpXGZlLvsx4e2HqJ0e4QAZQ49mHNw0TASThNjjMiIyew8gS6FH1HWVNVGleuVtgZE2oQ1e_y3IoteAjIIN3t_AieBWyoIjEcy8QrcC2EHWC8NWDNsY7BAhOWjAP0pHdKbCNAg_yc1MpSLneeGbvhru_iFgS4LhpIYdD1YcbXhlCETpjdKplRg4s0mo1HJNK4NSPo1OVh6hYdxfH7acQbUInVxI56WNFv4F_B12WUoTlOCExDJBlGYCC3MnM8x9awHuxduUQ7UbNCZR6Cw0xE-jB78TdhUnKMJ4KFI24A097L4-JGtPoBp24fUhN4YXGVVLhbUryBRFBNrDUqrZ3DuG7CTZdhdTyQlGnmEspc23DgW8MaSl-DRFqhgzu6oxLe2zmNSrhSRlGwScIJMh1O_Dcq7S-aY4XsbFEbG2lsucqnQursv0-k7J5b1tJI_PSpuuo-U5HrRKZ010vZ6NfpiZ_lr0Ab4schkFHsaC7aTCi9zMEpgEfLxG3rcBm-MmCFkDjmTeaszxRqYCK0ibMOgjIE9si1BPnoeAvHwqPImtBIQS_1eZ3IZGslFtKNZaxNda_PzujUvtcsG9doGf_oRsp3KLm46xVYx5GktURZAfjx9J0Pj3JjfCt1dHY2ZjUAndEq9dzzAFSFrL59W6hn3z73_8b68VylXmbzik-qODt6MxDOv3DHH9v1KZ-wZrMRRmSt8yBWHJ16aAW4tFJATUTIkh7mAqfYq1SZBUVDQtGGreyH2rZdzpMP4UEOwazt6I_LahJRHuboI753RtDd7ZguucFT7CN6qGiNYxoiruiYszBDu8qro_PbSqtsdFVTN1soTj3Vg5pEgPOtmm3oQIleQIKnijN5uGBrr1pGBf6m8_kuWJTqGxpM-_D55ljNUh5YDQyYW4DRapKbHGi958HzxIFxMUGuNRNvQmfGq-emtH_vkvFgyZxQfv5dcspNBKz6Zljql0AxkPMnEwK4UV2kv2hjcyN3qGn6JZ5Xaabp0H2CqhJC2P0zQv7V5tXl2vr2wzPA-Nc9MYVarUSn4bodALjCmev8B46E5gUR6hgyPtXz1hYudy4w-ayxcu45WNRfggZkxA7RtMZttrcBvOi7-8iWq1CfeOzcZKvq-VsYlttNY1ivNhtfu5Vy0yT6gzxWvNppNK8aPat5dH0nrjx9S8aTHOrZlK54xtWY0Ir6yhK0V1c2oyuQFXvWrXpuosCBFWo7GQblFtMKbNRXoLgnWtGygjTNyApQjLXccilzemticUMohMFBiAV0jsFCtAnEzRwtqCk6F6OVKpatA1rt2I4WKvc7xFQxfzsMkWykL4XWW9BPbjt1RobM9JeyfhZP_0x8ohYf9FRNU64w7kMvWllTTZYXklyYvn8TXa2AUIJPMAgn9cQxUaZDZDYM_VclsIeyspDXMSJkSoQd2Q2aRf52crTeEcQUCO6vwoDyjysv52zQYuCoK-hYSaf0HYiMlA0sqpsbIqINVLlTuKN-zB1OQZWhBKB72p476UTTf1yJR5Rk6gFk8QZqmtLKx0UlOwUEH-IWfHV0a1DS4O55kfXgfqxgTRjc8DUkf_Mnh3xj-d0b-jUGB9Dt_AZakzseLxR9bMJFNiAoM_wvMBcq4yhL0wVUbgn_1AzKXa0VhQ2H6oOVCN9a-ltCtU1kyszqY_SHkbLP1wCCdKlzhRTqF9X6hMY56WwDFPeYmvzmSqFiLvftl_0YM5BgUxCVqIbK0oe40JfS6Kbo8sB-bjU4wZ3UucGTlDCNdKTPCY6YWkFytz6p7zwnruUOhgVjJR60TpcCU3KV3ZsuaiSW8b88qWOLhnTa6B2qikQS-olFkU6BuVDsgz6WdEcxzpPT5B13e4AMN3chsuge8RHBWIlDowSw0MhMRFNakXxKROowLfAxsaeDOgBpWj-nqlnXGYpJrYSg2o0ZJDCTU1eIvz5qc-IUPh5RSzE3p7iH5jDLgtN-GnPhm4497141vXgtPqIs_iY5DP1vy3xFbHRJW-VMOMwvwcAq09HTRc5HYxNnr2q0XZbKMlzvYPn6Um9mUCl-MrJLrA5Xh_PPoczJxjg7gg19hicTZQT565qs7Biisc8lYpzEu2ZAo7TarJnchVxoanMI65cjGLFDXoYUqdDbxVBfu1uUxvif-0X_FfcjlTXi2ExzIH0zFiqcyapSMnTfakiTyP4QsYn_eiGtfRKOlwrMZu1GJDJfYp6rAPrfsnWfFPFNpjWFiz3gKsLRsRPaNnzG7huOMlgealtWZGHLcsqVYNi-mRBugpVXk4hN8lcH68P35zdnECB2enb47eXl3sj4_OTj_HsjmUubqRlrWyDuJjPQMrA5FLd1ZIzYDwcm6qOkOgimI0agcEvU2FHpjS74GVzuTk7uPNz2htNUDQPoSoYUBLhoJr5P0h2VPqoBsn5AMZ10NqFNG3hHbMXErgQgqKATsU11asUGJJdUDMZlbOiHVCdKrDo8vx0enBmN5MyCF657pLcbgYk0VPvY1CPiHmel2iRIcjMlkDn8V85ahYYc0SG4xMWz-3ppzNg3pmhVHaUzSh9PotVH_BULgPmSykpmEaHQLk0AGP-UxcRjTGyly0YCYyGb8xOOAeq0PxIPI68K_idmB-nsWrreu1DWlcRwO4icBvsRNCt0Bqx_Q6-U6kHhcF4ZvSwlLpjMtLbCMeGnC_GkI_dLqZEjdZcE07vk4FqOxuxbF5QsP-WWpca9bzEUXXhkTWoPmaa7SGDn-KDtfsJGgK8J5A61OF-J9aIRuS_jgY8_R-6vcJjP774E_7p29Hl0_ummifTXMfD6nE4dHF6GBMpb6lIQQmi_GVA7cUSIU72b_4fjQ-P94_GBFEimuZGEQgiFlL4FCaC7XYAbi6eItRKd6nq3gRhLutqvSiQKqzdEGGgeDIni5XU5mu0lwmrMCULzP_kKr6-DheJ4ZjKFeQQ0HWDLY2ibuQJsNJ3Ic0qTYiMQ1Kw4QauXbYyiTsnQLqANKtVCZpmw3n5SLPzVJmoI12UjscE7k-pNeEwpnMBjelH2jjB_zOXGbR6Z2PTg-PTt8i_LB_cDA6H48OgXj4hbBepaoQKOnY6z4E4g_Ll9wQClbes_EH8P4uy7zX4C8HGWdrPTjYPz0YHR-PDtm-G0vOLbNYikU6NCIj01ylnqo4MWC_VTggUL6tQzgHJWfM4RU7UI1xB-qXhYlG9z81ZWC2h3kjRqXDZEreKVO6fAVT3Kjm5TtPe1A6pfbsiwjraX6OwqcvYikUdnug9NTYBRmKDneYNOkvVdbBuoPdvjodX4z2ubf1p4vRd6MD_rj_w_7R-Oj07fXRKQaPHDPyaDZJ6QhlojHcJKczWVEubhCxEYTAIXcVOdxYK3RpjENshoGJM3D552M4uzgcXcDrH5nBfTi6ZH5ASM4RiFJUg2G8MSJEYiaUdh4m-NQElsbeImAikP-L9LGESPERsAze_CVT4rGdUucmkgHu58K3iO_DFu09YaFXdHMS9OXoAsVJL4G6qSDLC94X6OCQdjBEBcPNTgiTevq1cTV-vLKzBnmbssMJ0uomcachDyOo2to2xm6PKHjgtJpOUTBrIV5odq0y1yJ5VsFQWaos8F54XTXpX3GpbaXzbjDg-1BHC7GtLe4zlB8upYflPGxdYJuhKpMRmLCFTNUUqUTBFncb9rxH6x5b4PaEjgaEEno0mNGiW5ZHQrUCtI055wPEbqYSyBWHF3Vhob4cBv_qnsEH4n5j7M0Wtw4fm8fpg5ZP40gXzdKalaqmKpiqGLl-VzqP0mE8AhGD9nAddBfiHew-_93X6HxYlajGvpDOYY2-gZw2XNNWm1PvvIiGJ3ajUZuPZnd4J62arobviTr-Abq8YwYttAr2jbB9V21SC2zSyOEYhCEwdoLWiRQKE7x2PT4ykg8tFQbaveBNRcMA2sjhe5V9QFfynnGcPuTC-TBQmcEHbLt9KWYPT1l25Jr91mo9h8SeNiqzLrSD5XqS-nVv2regbNYi7LgUt7fZ0tbew1btvOn3t1o4xoK-YDx9i6Vj7gICbUsTgDnaSZ7nokD4AKs2GHwxOB5g8JjhEjORPHAklKWS4gze5Yj0orAPA3sxoCvt3dlUWrLKUyZOCxZtDsfNe9HYOk_E_PEPZ4zFYbqH4WQFIxUMFUSjhJcjYE_70ykamzegfiynDrEehXl9uMZhE2XtERvkWhWWwyKmGLKeVGgscsl3WJ1Ch7g7WIpVHeUIj2HZuhcgWgO6gLCYmoY9rq-N_UnbUpXq-U_I_YZD-AF35ECo8RCsWtWTGrv_G7HkNc7YMGArCHleh4JvMPAuHhVA5b6XcGP8nGISbZZUtYk7AS7QwSvcJUwbQblbe-BULrUnHVqYO0ZPJM3WM65Ccm1wmquwi6YTY1v4JhCDcPFWEW-HOBi2DGcTCJ74hXKOgxUnbWTJ55KMHtWPZSg04eYlCrlBTKcUDdaWG-MgKQiDLJuuqU5i_5_JfxTRGhHxN4EDoX1qUG8aVZmKhFMzjVjCB016wl6LufMxvk5Fge0-muJDilf1PfTgcZQf5jhvY_lwMx-j-jyG5VMNPkDzH6WhNIKXRwtu2-x9lHUS2STwcM8itaUP0Air6tmBp-5Z2EAk7aBhjsI6R7bF-vZkVae9HMOydUAbEiey-p3OTJEYn2Rsj9i_NAjEVGxi5xPJy2t-l5OsE4MpSxc5r8gBkAOpZ0pL2msleKcOUR0TosqE179m_KAOVaYid_KhKknkYzRE8cyxHcfLTaInne7CsXWFQlXeog-PBKQ2dunVB7LEZCHu1ya6N2n9R-iA9aq-h8SXJEmvzWoKVlzzXm_IG9spkcCIcWuKu5lfVhY87gonfxS8B5X9YnefwVdfDm5WPtgIhfGCmmLCnYqC31dFQMhFwuTaJZ8HofsqgdHpxdnx8QnmCBejP1-NLsdPj9U1o8eaHV3XKt1m-fLXpatPv_s06FpdBWP6OkaV7ZRsj3PzCPhFRILss59bGffVMNoWKR5zkYXNNRXQB19AA8572QC5iOVBhbSs3lMhYkI-YOxLLPnwg-Z2OyKrZFkvqfPJRpR3b0r56zLAJ0uKDOcFD5CdP3xctarkYsKFXqVne0DmbkIkWwcdOskAo1HGnariegeswNIaYlIaOiLDQL0T04bTwE9GrXprJLI0ecGyIpyfXY7hxmQrnl5iXCGJDB99D814Fl1R1Tf40ODL0V4p9TdpA2PLSl9ajYa95hRJxQdfjRv70hlJqLZhUiGQ8ho8dEMbX5HaoTBFmVPIjSei3LMGWYSPyBo2Fu8T5Q2_wVA05I1mSQXvutBtMdmTGdyp5u6HJA17MGOqI5FZSXMbVnJTIShHbV-KJFeDuXDYjsCzYs3yZetQgnAuCKXjfE94O1JY-2HjNCZGILRbIoKLkWtSn4iBA9oIEDCjeSg-CL35xFjgP1GU-kOCeO352cX4c7i5qXS4osMxZwwGxDInxvmpFUXc4N8k8iLHSuV05lgTPAstDN_rhUw_DN8HnVDZh-EinJ2RwDkyeFPUOz6jS0zpnBs0a4THa8whB3GpV4S3bQdx0CLHd7XrqWvF5imbgI0K6v3pJzb526g8Y09adefPomRfE0Pn9HR0wXw2mpirI0jnRuFZVLeB9ymoOjTACg_c5J_heIdgpxo8N9xdN8jknUqrLVF7Ie1o-D7yGqtnGN7jFnwu16EmYcjBBy4yrNYtC1S2F8979Y4qyKyY-ooJzMksHQCUIvyDTVEuQS033xrOb2QHhVsoQz9xmzHuYMiFnpVihp8MPksgoJnNciy5zVWWSR35uegCHZGEELGh84yoVx0gOg2fYCSmHhQeGhBHh6bX9TBGWhGHGinF-aU3Vsyq8wAnocxKtCaCnYMo4gYzQ6fR4QFSMpxsEU6Emct34V7ea6mNJtDxu8uz0x6agKxM6yMc34yw8mYo4K12tnaRn26sB0On4DDkiLf0IjwUe4ONhn3WgXCfzqUo-mGvUwf3V1H41wm_M2uqRORsYArHrmJGEDp3p6bO8-k13sBC2hlisBx_vBk1zqMjxDYc2MnjVH8LpOhwEE3cTfGaHsvKxQ2lwQ1RH-PZM9Q7Itcw7Eoer6XGscrLfLKSPFHdkTRXrPqFNTe5XODmUa4tTqqAc1LVGSmIJ6Yoov4DevlO2DnsvFgUcMO7DpAchr_i9PADpBe92Hf0YYEkt8f7zuMpQg2a4fpBl2d5xrtd4_FEZCgIHapPScMgkN4qPCWNOpxx5vBA1OqsLdbG6oyi5lFKW8gzW9KlX50y3WPVG6eS1BtLq52k8E1bGHF3_05IWSS0uxoPNFpffI4rIWapmyuplW_g3305R5s0E_c2_h8iqPdxA1cAAA)

## Identity and student state

| Model | Primary key | Purpose |
| --- | --- | --- |
| `User` | `id` (NMEC, bare digits) | Student/admin account. `email` nullable + unique, `role` is `USER`/`ADMIN`/`SUPERUSER` |
| `Session` | `tokenHash` | Opaque session; stores `sha256(cookie token)`, `userId`, `expiresAt` |
| `Enrollment` | `(userId, classId)` | Mirror of the student's current class assignments, per class |
| `PlannerState` | `(userId, year)` | Cross-device planner payload — see the caveat below |
| `StudentCourseMetadata` | `(nmec, courseId)` | Cached `festId` scraped from SIGARRA; safe to drop |

A student legitimately has **several `Enrollment` rows for one course unit** — one per lesson type
(`T`, `TP`, `P`). “Enrolled in BD” is not one row; it is the set of classes they attend.

`Session` and `User` are the only identity tables with endpoints today; everything else is 🚧.

## Catalog

| Model | Primary key | Purpose |
| --- | --- | --- |
| `Faculty` | `acronym` (`FEUP`) | Faculty; `name` nullable |
| `Course` | `id` (SIGARRA course id) | A degree **in one academic year**; `year`, `courseType`, `url` |
| `FacultyCourse` | `(facultyId, courseId)` | Explicit many-to-many: courses can be shared by faculties |
| `CourseUnit` | `id` (serial) | Abstract, year-agnostic subject (`BD`); belongs to a `Course` |
| `Occurrence` | `(id, year)` | The unit **actually taught** in a course/year; owns classes and periods |
| `Class` | `id` (serial) | A class/turma (`1LEIC01`); belongs to one occurrence |
| `ScheduleSlot` | `id` (SIGARRA lesson id) | One lesson: type, day, start minute, duration, room |
| `SlotClass` | `(slotId, classId)` | Explicit many-to-many: one lecture can serve many classes |
| `Professor` | `id` (SIGARRA code) | Teacher; `acronym` and `name` nullable |
| `SlotProfessor` | `(slotId, professorId)` | Explicit many-to-many: teachers assigned to a lesson |

### The hierarchy that matters

```
Course (L.EIC, 2025)
  └── CourseUnit (BD)                  abstract subject, one per course
        └── Occurrence (BD, L.EIC, 2025)   the teaching instance; PK (id, year)
              ├── Class (1LEIC01, …)       each class has its own slots
              │     └── SlotClass ──▶ ScheduleSlot (T/TP/P, day, time, room)
              └── ExchangePeriod           when exchanges are open
```

- **`Course` is per academic year.** The same degree next year is a different `Course` row with a
  different SIGARRA id.
- **`CourseUnit` is year-agnostic but course-scoped** (`courseId` is required). The same subject in
  another course is another row; the header comment about sharing one row across courses is not what
  the schema enforces yet.
- **`Occurrence` is the hinge.** Classes, exchange periods, enrollment options and exchange items all
  point at it, never at `CourseUnit`.
- **`Occurrence.id` alone is not unique** — SIGARRA reuses the id across years — hence the composite
  `(id, year)` PK. The natural key `(courseUnitId, year, courseId)` rejects duplicate inserts.
- **A lesson can serve many classes.** That is why the class link is `SlotClass`, not a `classId` on
  the slot: folding it in would make a shared `T` lecture unrepresentable.

## Exchanges

| Model | Primary key | Purpose |
| --- | --- | --- |
| `ExchangeRequest` | `id` (uuid) | One request; `type`, `status`, `adminState`, creator, optional target |
| `ExchangeItem` | `(requestId, userId, occurrenceId, occurrenceYear)` | One participant's move: `fromClass → toClass` |
| `ExchangePeriod` | `(occurrenceId, occurrenceYear, startsAt, endsAt)` | Exchange window, **per occurrence** |

- `type` is `DIRECT` / `MARKETPLACE` / `URGENT` — the legacy `getExchangeType()` sniffing is gone.
- `status` is the student-side lifecycle: `PENDING → ACCEPTED | CANCELLED`.
- `adminState` is separate: `UNTREATED` / `TREATED` / `REJECTED` / `AWAITING_INFORMATION`.
  Two orthogonal state machines, not a pile of booleans that can disagree.
- **One `ExchangeItem` per participant.** A direct swap needs two rows (one per student), each with
  its own `from`/`to` and its own `accepted` flag. Acceptance is derived: an exchange is accepted
  when **every** item is accepted.
- Composite foreign keys `(fromClassId, occurrenceId, occurrenceYear)` and
  `(toClassId, occurrenceId, occurrenceYear)` guarantee both classes belong to the same occurrence as
  the item.
- `ExchangePeriod` is occurrence-scoped on purpose. Opening a whole course is a fan-out across its
  occurrences inside one transaction; the legacy `is_course_expiration` flag is gone.
- `hash` backs email verification links; `lastValidated` backs revalidation.

## Enrollment requests

| Model | Primary key | Purpose |
| --- | --- | --- |
| `EnrollmentRequest` | `id` (uuid) | A student's request to enrol in / drop units |
| `EnrollmentRequestOption` | `(requestId, occurrenceId, occurrenceYear)` | One unit choice; `enrolling: false` means drop |

`EnrollmentRequest` reuses `ExchangeStatus` and `AdminValidationState` — the lifecycle is the same
three states. The request is **not** the enrolment: approving it creates/removes `Enrollment` rows.
The option carries no target class; the legacy body never sent one either.

## Admin scope

| Model | Primary key | Purpose |
| --- | --- | --- |
| `AdminCourse` | `(userId, courseId)` | Courses an admin may manage |
| `AdminOccurrence` | `(userId, occurrenceId, occurrenceYear)` | Occurrences an admin may manage |

`User.role` is the **global tier**; these two tables are the **scope**. A route that mutates an
exchange must check both — role alone is not enough. No implemented route does this yet.

## Enums

| Enum | Values |
| --- | --- |
| `UserRole` | `USER`, `ADMIN`, `SUPERUSER` (ascending hierarchy) |
| `ExchangeType` | `DIRECT`, `MARKETPLACE`, `URGENT` |
| `ExchangeStatus` | `PENDING`, `ACCEPTED`, `CANCELLED` |
| `AdminValidationState` | `UNTREATED`, `TREATED`, `REJECTED`, `AWAITING_INFORMATION` |

Localization, class names and lesson types stay strings because they are SIGARRA data, not TTS
decisions. Lesson types are `T`, `TP`, `P`, `PL`, `OT`, `O`, `E`; `dayOfWeek` is `0 = Sunday` and
times are **minutes since midnight**, not decimal hours — the legacy float comparisons are gone.

## Schema caveats

Two places where the code and the design document disagree. Resolve these before implementing the
matching feature:

1. **`PlannerState.state` is a string, not JSON.** The contract comments describe a hash of the
   planner tree (the backend is dumb storage, the frontend canonicalises). `endpoints.md` still
   describes `{ state: <object>, schemaVersion }` stored as JSON. The contract is authoritative;
   the endpoint design needs reconciling.
2. **The contract header mentions a catalog “sync job”.** No sync job exists — the catalog is loaded
   from the committed fixture by `db:seed` (see
   [Architecture overview](Architecture-overview#the-catalog-is-a-snapshot-not-a-live-mirror)).

## See also

- [Architecture overview](Architecture-overview) — where the database sits
- [Glossary](Glossary) — course vs course unit vs occurrence vs class
- [Planned endpoints](Planned-endpoints) — which entities will get routes
- [Database guide](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/database.md) — contract, migrations, recovery
- *Data model reference* 🚧 · *Legacy schema mapping* 🚧

---

*Last verified: 2026-10-27*
